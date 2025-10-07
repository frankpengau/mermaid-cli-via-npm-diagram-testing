# Mermaid CLI (via NPM) - Diagram Generation
## Local Development
Creating Mermaid Diagram for diagram.mmd (input file) to diagram.svg (output file)

Commands:
```sh
npm run render # Regular render
npm run render-dark # Render in dark theme with transparent background
npm run convert # Convert markdown mermaid code snippets into mermaid image references
npm run mmdc -- -i diagram.mmd -o diagram.svg # Pass in custom arguments for mermaid cli
```
