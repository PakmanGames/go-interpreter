# go interpreter

Following along from [Writing An Interpreter In Go](https://interpreterbook.com/) by Thorsten Ball

## Misc Notes

Use go formatter to format overwrite file

```bash
gofmt -w filename.go
```

## Lexer

"Tokenizes" source code  
Tokens are small data structures that can be fed into a parser to turn into an AST

Source Code --> Tokens --> Abstract Syntax Tree

## Future TODOs

- [ ] Update lexer to include filename and line number
- [ ] Full support for Unicode + emojis, instead of just ASCII characters
