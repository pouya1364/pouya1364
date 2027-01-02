# Pouya Amani

**Senior Full-Stack Engineer working with PHP (Symfony), Go, TypeScript, and React. Based in Germany.**

I build web applications, developer tools, and AI agent tooling, and I fix bugs in open-source software other people depend on.

## AI and agent tooling

- [**paperwork-desk**](https://github.com/pouya1364/paperwork-desk): explains official letters and bills, with deadlines computed by script from verified country rules instead of guessed by a model
- [**subagent-doctor**](https://github.com/pouya1364/subagent-doctor): finds out why a custom coding subagent doesn't load or get used, and what each one costs
- [**skill-recorder**](https://github.com/pouya1364/skill-recorder): finds workflows you repeat with a coding agent and turns them into reusable skills

## Open-source contributions

**Merged**

- **Go**: [fixed a panic in `x/tools` (used by goimports and gopls) when removing duplicate imports](https://go.dev/cl/875385)
- **Hugo**: [stopped `truncate` from cutting character references in half](https://github.com/gohugoio/hugo/pull/15787)
- **urfave/cli**: [skip nil values from a map source](https://github.com/urfave/cli/pull/2588)
- **chroma**: [PowerShell ternaries and label colons](https://github.com/alecthomas/chroma/pull/1670), [Rego raw strings](https://github.com/alecthomas/chroma/pull/1666)
- **mimetype**: [detect AIFF-C files](https://github.com/gabriel-vasile/mimetype/pull/879)
- **tablewriter**: [keep multi-line Markdown headers on one line](https://github.com/olekukonko/tablewriter/pull/404)
- **Symfony**: 
  - [stop HttpClient from reusing a connection to the wrong IP with the `resolve` option](https://github.com/symfony/symfony/pull/71013)
  - [stop answering ignored webhooks as rejected](https://github.com/symfony/symfony/pull/71015)
  - [let Mailer failover avoid sending an SMTP email twice when the server's reply is lost](https://github.com/symfony/symfony/pull/71042)
  - [drop the unmaintained `pretty-error` package and its vulnerable dependencies from Webpack Encore](https://github.com/symfony/webpack-encore/pull/1590)

**In review**

- **PHP**: [`opcache.preload` silently ignored in FPM pools](https://github.com/php/php-src/pull/26501), [`array_key_exists()` copying the symbol table](https://github.com/php/php-src/pull/26490)
- **Go**: [final sigma handling in `x/text/cases`](https://github.com/golang/text/pull/91)
- **sqlc**: [function overload resolution](https://github.com/sqlc-dev/sqlc/pull/4763)

[All merged pull requests](https://github.com/search?q=is:pr+is:merged+author:pouya1364+-user:pouya1364&type=pullrequests)

## Libraries

- [**probabilistic-php**](https://github.com/pouya1364/probabilistic-php): Bloom filters, HyperLogLog and more in pure PHP, with [Laravel](https://github.com/pouya1364/probabilistic-laravel) and [Symfony](https://github.com/pouya1364/probabilistic-bundle) integrations
- [**dateparse**](https://github.com/pouya1364/dateparse): parse dates in unknown formats in Go; fixes silent errors in araddon/dateparse, which it can replace with one line
- [**pkgsite**](https://github.com/pouya1364/pkgsite): typed Go client for the pkg.go.dev API
- [**de-plz**](https://github.com/pouya1364/de-plz): German postal code validation and state lookup for TypeScript, also for [PHP](https://github.com/pouya1364/de-plz-php) and [Laravel](https://github.com/pouya1364/de-plz-laravel)

## Writing

- [The Go date parser that turns 1 PM into January](https://dev.to/pouya1364/the-go-date-parser-that-turns-1pm-into-january-77k)
- [Why Claude Code ignores your subagent](https://dev.to/pouya1364/why-claude-code-ignores-your-subagent-and-how-to-find-out-42i4)
