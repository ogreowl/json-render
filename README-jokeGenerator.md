# Joke Generator

This document explains how to use the standalone joke generator component.

## Installation

To use the joke generator, clone the repository and install the dependencies:

```bash
git clone https://github.com/ogreowl/json-render.git
cd json-render
npm install
```

## Usage

To run the joke generator, use the following command:

```bash
node jokeGenerator.js
```

This will generate a random joke and display it in the console.

## Examples

### Display a Joke

```bash
$ node jokeGenerator.js
Why don’t scientists trust atoms? Because they make up everything! 
```

### Customize the Joke Style

You can also customize the output style by modifying the `style` parameter in the script. Here's an example:

```javascript
const jokeGenerator = require('./jokeGenerator');
jokeGenerator.setStyle('funny');
console.log(jokeGenerator.getJoke());
```

## Contributing

If you would like to contribute to the project, please fork the repository and submit a pull request.