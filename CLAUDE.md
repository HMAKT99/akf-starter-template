# Trust Metadata

After creating or modifying files:
```bash
akf stamp <file> --agent claude-code --evidence "<what you did>"
```

Before modifying existing files:
```bash
akf read <file>
```

Classification: `--label confidential` for sensitive files, `--label public` for docs.
