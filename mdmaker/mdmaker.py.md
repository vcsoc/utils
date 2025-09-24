# mdmaker.py

## File Information

| Property | Value |
|----------|-------|
| **Full Path** | `B:\projects\utils\mdmaker\mdmaker.py` |
| **Language** | Python |
| **File Size** | 18,234 bytes |
| **Last Modified** | 2025-09-24 12:59:02 |
| **Total Lines** | 557 |
| **Non-blank Lines** | 486 |
| **Blank Lines** | 71 |

## Source Code

```python
#!/usr/bin/env python3
"""
MDMaker - A CLI tool to generate markdown or HTML files from code files.

This tool analyzes code files and generates formatted documentation with metadata
including file statistics, language detection, and syntax highlighting.
"""

import argparse
import os
import sys
from pathlib import Path
from datetime import datetime
import mimetypes
import re
from typing import Tuple, Optional


class LanguageDetector:
    """Detects programming language from file extension and content."""
    
    # Mapping of file extensions to language names and identifiers
    EXTENSION_MAP = {
        '.py': ('Python', 'python'),
        '.js': ('JavaScript', 'javascript'),
        '.ts': ('TypeScript', 'typescript'),
        '.java': ('Java', 'java'),
        '.cpp': ('C++', 'cpp'),
        '.c': ('C', 'c'),
        '.cs': ('C#', 'csharp'),
        '.php': ('PHP', 'php'),
        '.rb': ('Ruby', 'ruby'),
        '.go': ('Go', 'go'),
        '.rs': ('Rust', 'rust'),
        '.swift': ('Swift', 'swift'),
        '.kt': ('Kotlin', 'kotlin'),
        '.scala': ('Scala', 'scala'),
        '.r': ('R', 'r'),
        '.m': ('Objective-C', 'objc'),
        '.pl': ('Perl', 'perl'),
        '.lua': ('Lua', 'lua'),
        '.sh': ('Shell', 'bash'),
        '.bash': ('Bash', 'bash'),
        '.zsh': ('Zsh', 'zsh'),
        '.ps1': ('PowerShell', 'powershell'),
        '.bat': ('Batch', 'batch'),
        '.cmd': ('Command', 'batch'),
        '.html': ('HTML', 'html'),
        '.htm': ('HTML', 'html'),
        '.css': ('CSS', 'css'),
        '.scss': ('SCSS', 'scss'),
        '.sass': ('Sass', 'sass'),
        '.less': ('Less', 'less'),
        '.xml': ('XML', 'xml'),
        '.json': ('JSON', 'json'),
        '.yaml': ('YAML', 'yaml'),
        '.yml': ('YAML', 'yaml'),
        '.toml': ('TOML', 'toml'),
        '.ini': ('INI', 'ini'),
        '.cfg': ('Config', 'ini'),
        '.conf': ('Config', 'apache'),
        '.sql': ('SQL', 'sql'),
        '.md': ('Markdown', 'markdown'),
        '.tex': ('LaTeX', 'latex'),
        '.dockerfile': ('Dockerfile', 'dockerfile'),
        '.dockerignore': ('Docker Ignore', 'gitignore'),
        '.gitignore': ('Git Ignore', 'gitignore'),
        '.gitattributes': ('Git Attributes', 'gitattributes'),
        '.makefile': ('Makefile', 'makefile'),
        '.cmake': ('CMake', 'cmake'),
        '.gradle': ('Gradle', 'gradle'),
        '.maven': ('Maven', 'xml'),
        '.vue': ('Vue.js', 'vue'),
        '.jsx': ('JSX', 'jsx'),
        '.tsx': ('TSX', 'tsx'),
        '.dart': ('Dart', 'dart'),
        '.h': ('C Header', 'c'),
        '.hpp': ('C++ Header', 'cpp'),
        '.hxx': ('C++ Header', 'cpp'),
        '.asm': ('Assembly', 'asm'),
        '.s': ('Assembly', 'asm'),
        '.vb': ('Visual Basic', 'vbnet'),
        '.fs': ('F#', 'fsharp'),
        '.clj': ('Clojure', 'clojure'),
        '.hs': ('Haskell', 'haskell'),
        '.elm': ('Elm', 'elm'),
        '.ex': ('Elixir', 'elixir'),
        '.erl': ('Erlang', 'erlang'),
        '.ml': ('OCaml', 'ocaml'),
        '.pas': ('Pascal', 'pascal'),
        '.d': ('D', 'd'),
        '.nim': ('Nim', 'nim'),
        '.cr': ('Crystal', 'crystal'),
        '.jl': ('Julia', 'julia'),
        '.proto': ('Protocol Buffer', 'protobuf'),
        '.thrift': ('Thrift', 'thrift'),
        '.graphql': ('GraphQL', 'graphql'),
        '.solidity': ('Solidity', 'solidity'),
        '.sol': ('Solidity', 'solidity'),
    }
    
    # Common shebang patterns
    SHEBANG_MAP = {
        'python': ('Python', 'python'),
        'node': ('JavaScript', 'javascript'),
        'bash': ('Bash', 'bash'),
        'sh': ('Shell', 'bash'),
        'zsh': ('Zsh', 'zsh'),
        'fish': ('Fish', 'fish'),
        'ruby': ('Ruby', 'ruby'),
        'perl': ('Perl', 'perl'),
        'php': ('PHP', 'php'),
    }
    
    @classmethod
    def detect_language(cls, file_path: Path) -> Tuple[str, str]:
        """
        Detect programming language from file extension and content.
        
        Args:
            file_path: Path to the file
            
        Returns:
            Tuple of (language_name, language_id)
        """
        # Get file extension
        ext = file_path.suffix.lower()
        
        # Special case for files without extension
        if not ext:
            # Check filename patterns
            filename_lower = file_path.name.lower()
            if filename_lower in ['dockerfile', 'makefile', 'cmakelists.txt']:
                return cls.EXTENSION_MAP.get(f'.{filename_lower}', ('Text', 'text'))
            
            # Try to read shebang
            try:
                with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
                    first_line = f.readline().strip()
                    if first_line.startswith('#!'):
                        for pattern, (lang_name, lang_id) in cls.SHEBANG_MAP.items():
                            if pattern in first_line.lower():
                                return (lang_name, lang_id)
            except Exception:
                pass
            
            return ('Text', 'text')
        
        # Check extension mapping
        if ext in cls.EXTENSION_MAP:
            return cls.EXTENSION_MAP[ext]
        
        # Fallback to text
        return ('Text', 'text')


class FileAnalyzer:
    """Analyzes code files and extracts metadata."""
    
    @staticmethod
    def analyze_file(file_path: Path) -> dict:
        """
        Analyze a code file and extract metadata.
        
        Args:
            file_path: Path to the file to analyze
            
        Returns:
            Dictionary containing file metadata
        """
        try:
            # Get file stats
            stat = file_path.stat()
            
            # Read file content
            with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
                lines = f.readlines()
            
            # Count lines
            total_lines = len(lines)
            non_blank_lines = len([line for line in lines if line.strip()])
            
            # Detect language
            lang_name, lang_id = LanguageDetector.detect_language(file_path)
            
            # Get modification time
            mod_time = datetime.fromtimestamp(stat.st_mtime)
            
            return {
                'path': str(file_path.absolute()),
                'filename': file_path.name,
                'size': stat.st_size,
                'modified': mod_time,
                'total_lines': total_lines,
                'non_blank_lines': non_blank_lines,
                'blank_lines': total_lines - non_blank_lines,
                'language_name': lang_name,
                'language_id': lang_id,
                'content': ''.join(lines),
                'lines': lines
            }
            
        except Exception as e:
            raise Exception(f"Error analyzing file {file_path}: {str(e)}")


class MarkdownGenerator:
    """Generates markdown output from file analysis."""
    
    @staticmethod
    def generate(analysis: dict, include_content: bool = True) -> str:
        """
        Generate markdown content from file analysis.
        
        Args:
            analysis: File analysis data
            include_content: Whether to include the file content
            
        Returns:
            Markdown formatted string
        """
        md = []
        
        # Header
        md.append(f"# {analysis['filename']}")
        md.append("")
        
        # Metadata table
        md.append("## File Information")
        md.append("")
        md.append("| Property | Value |")
        md.append("|----------|-------|")
        md.append(f"| **Full Path** | `{analysis['path']}` |")
        md.append(f"| **Language** | {analysis['language_name']} |")
        md.append(f"| **File Size** | {analysis['size']:,} bytes |")
        md.append(f"| **Last Modified** | {analysis['modified'].strftime('%Y-%m-%d %H:%M:%S')} |")
        md.append(f"| **Total Lines** | {analysis['total_lines']:,} |")
        md.append(f"| **Non-blank Lines** | {analysis['non_blank_lines']:,} |")
        md.append(f"| **Blank Lines** | {analysis['blank_lines']:,} |")
        md.append("")
        
        # Content
        if include_content:
            md.append("## Source Code")
            md.append("")
            md.append(f"```{analysis['language_id']}")
            md.append(analysis['content'].rstrip())
            md.append("```")
            md.append("")
        
        # Footer
        md.append("---")
        md.append(f"*Generated by MDMaker on {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}*")
        
        return '\n'.join(md)


class HTMLGenerator:
    """Generates HTML output from file analysis."""
    
    @staticmethod
    def generate(analysis: dict, include_content: bool = True) -> str:
        """
        Generate HTML content from file analysis.
        
        Args:
            analysis: File analysis data
            include_content: Whether to include the file content
            
        Returns:
            HTML formatted string
        """
        # Escape HTML characters in content
        content = analysis['content'].replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')
        
        html = f"""<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{analysis['filename']} - Code Documentation</title>
    <style>
        body {{
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
            background-color: #f8f9fa;
            color: #333;
        }}
        .container {{
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }}
        h1 {{
            color: #2c3e50;
            border-bottom: 3px solid #3498db;
            padding-bottom: 10px;
            margin-bottom: 30px;
        }}
        h2 {{
            color: #34495e;
            margin-top: 30px;
            margin-bottom: 15px;
        }}
        .info-table {{
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 30px;
            font-size: 14px;
        }}
        .info-table th, .info-table td {{
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }}
        .info-table th {{
            background-color: #f8f9fa;
            font-weight: 600;
            width: 200px;
        }}
        .info-table td {{
            font-family: 'Courier New', monospace;
            background-color: #fff;
        }}
        .code-container {{
            background-color: #f8f9fa;
            border: 1px solid #e9ecef;
            border-radius: 6px;
            overflow: hidden;
        }}
        .code-header {{
            background-color: #e9ecef;
            padding: 10px 15px;
            font-weight: 600;
            color: #495057;
            font-size: 14px;
        }}
        .code-content {{
            padding: 20px;
            overflow-x: auto;
        }}
        pre {{
            margin: 0;
            font-family: 'Courier New', Monaco, monospace;
            font-size: 13px;
            line-height: 1.4;
            white-space: pre-wrap;
            word-wrap: break-word;
        }}
        .footer {{
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid #eee;
            font-style: italic;
            color: #666;
            text-align: center;
        }}
        .language-badge {{
            display: inline-block;
            background-color: #3498db;
            color: white;
            padding: 4px 12px;
            border-radius: 15px;
            font-size: 12px;
            font-weight: 500;
        }}
    </style>
</head>
<body>
    <div class="container">
        <h1>{analysis['filename']}</h1>
        
        <h2>📄 File Information</h2>
        <table class="info-table">
            <tr>
                <th>Full Path</th>
                <td>{analysis['path']}</td>
            </tr>
            <tr>
                <th>Language</th>
                <td><span class="language-badge">{analysis['language_name']}</span></td>
            </tr>
            <tr>
                <th>File Size</th>
                <td>{analysis['size']:,} bytes</td>
            </tr>
            <tr>
                <th>Last Modified</th>
                <td>{analysis['modified'].strftime('%Y-%m-%d %H:%M:%S')}</td>
            </tr>
            <tr>
                <th>Total Lines</th>
                <td>{analysis['total_lines']:,}</td>
            </tr>
            <tr>
                <th>Non-blank Lines</th>
                <td>{analysis['non_blank_lines']:,}</td>
            </tr>
            <tr>
                <th>Blank Lines</th>
                <td>{analysis['blank_lines']:,}</td>
            </tr>
        </table>"""

        if include_content:
            html += f"""
        <h2>💻 Source Code</h2>
        <div class="code-container">
            <div class="code-header">
                {analysis['language_name']} ({analysis['filename']})
            </div>
            <div class="code-content">
                <pre><code>{content}</code></pre>
            </div>
        </div>"""

        html += f"""
        <div class="footer">
            Generated by MDMaker on {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}
        </div>
    </div>
</body>
</html>"""
        
        return html


def main():
    """Main CLI function."""
    parser = argparse.ArgumentParser(
        description="Generate markdown or HTML documentation from code files",
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
Examples:
  %(prog)s script.py                    # Generate script.py.md
  %(prog)s script.py -o docs.md        # Generate docs.md
  %(prog)s script.py --html            # Generate script.py.html
  %(prog)s script.py -f html -o doc.html  # Generate doc.html
  %(prog)s script.py --no-content      # Generate without source code
        """
    )
    
    parser.add_argument(
        'input_file',
        type=str,
        help='Path to the input code file'
    )
    
    parser.add_argument(
        '-o', '--output',
        type=str,
        help='Output file path (default: input_file with .md or .html extension)'
    )
    
    parser.add_argument(
        '-f', '--format',
        choices=['markdown', 'html', 'md'],
        default='markdown',
        help='Output format (default: markdown)'
    )
    
    parser.add_argument(
        '--html',
        action='store_true',
        help='Generate HTML output (shortcut for -f html)'
    )
    
    parser.add_argument(
        '--no-content',
        action='store_true',
        help='Generate only metadata without source code content'
    )
    
    parser.add_argument(
        '--force',
        action='store_true',
        help='Overwrite output file if it exists'
    )
    
    parser.add_argument(
        '-v', '--verbose',
        action='store_true',
        help='Verbose output'
    )
    
    args = parser.parse_args()
    
    # Validate input file
    input_path = Path(args.input_file)
    if not input_path.exists():
        print(f"Error: Input file '{input_path}' does not exist.", file=sys.stderr)
        sys.exit(1)
    
    if not input_path.is_file():
        print(f"Error: '{input_path}' is not a file.", file=sys.stderr)
        sys.exit(1)
    
    # Determine output format
    output_format = 'html' if args.html else args.format
    if output_format == 'md':
        output_format = 'markdown'
    
    # Determine output file path
    if args.output:
        output_path = Path(args.output)
    else:
        if output_format == 'html':
            output_path = input_path.with_suffix(input_path.suffix + '.html')
        else:
            output_path = input_path.with_suffix(input_path.suffix + '.md')
    
    # Check if output file exists
    if output_path.exists() and not args.force:
        print(f"Error: Output file '{output_path}' already exists. Use --force to overwrite.", file=sys.stderr)
        sys.exit(1)
    
    try:
        if args.verbose:
            print(f"Analyzing file: {input_path}")
        
        # Analyze the input file
        analysis = FileAnalyzer.analyze_file(input_path)
        
        if args.verbose:
            print(f"Detected language: {analysis['language_name']}")
            print(f"Total lines: {analysis['total_lines']:,}")
            print(f"Non-blank lines: {analysis['non_blank_lines']:,}")
        
        # Generate output
        include_content = not args.no_content
        
        if output_format == 'html':
            output_content = HTMLGenerator.generate(analysis, include_content)
        else:
            output_content = MarkdownGenerator.generate(analysis, include_content)
        
        # Write output file
        with open(output_path, 'w', encoding='utf-8') as f:
            f.write(output_content)
        
        print(f"Successfully generated {output_format.upper()} documentation: {output_path}")
        
        if args.verbose:
            print(f"Output file size: {len(output_content):,} characters")
    
    except Exception as e:
        print(f"Error: {str(e)}", file=sys.stderr)
        sys.exit(1)


if __name__ == '__main__':
    main()
```

---
*Generated by MDMaker on 2025-09-24 12:59:22*