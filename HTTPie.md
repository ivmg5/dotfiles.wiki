## How It Looks

<img width="1440" height="900" alt="HTTPie preview 1" title="HTTPie preview 1" src="https://github.com/user-attachments/assets/d6b8f659-29fa-4576-83ef-2d4fc43c644e" />

## Official Repository

[https://github.com/httpie/cli](https://github.com/httpie/cli)

## Requirements

Everything required for httpie is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

`curl` is powerful, but its syntax can be cryptic and hard to remember. **httpie** provides a friendlier interface for making HTTP requests: colored and formatted output, easier command structure, and JSON support out of the box. It makes testing APIs or debugging requests much more pleasant compared to writing long curl commands.

## Setup

In my dotfiles, there’s only one file related to httpie:

```
~/.config/httpie/config.json
```

That file simply defines some default options so I don’t have to type them every time—for example, making requests more verbose, showing all responses, and following redirects automatically. With this in place, httpie feels more convenient out of the box.

## Usage

Since httpie introduces its own command syntax, the best way to learn and explore it is through the official docs:

👉 [https://httpie.io/docs/cli/usage](https://httpie.io/docs/cli/usage)

That page covers the basics and advanced usage with clear examples.
