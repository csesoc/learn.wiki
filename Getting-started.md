## System requirements
To run and develop CSESoc Learn locally, you'll need the following installed:
- [Node.js](https://nodejs.dev/download/package-manager)
- [Yarn](https://yarnpkg.com/getting-started/install)
- [Rust](https://www.rust-lang.org/tools/install)
- [GitHub CLI](https://cli.github.com/) - _optional but strongly recommended to make working with Git easier_

## Getting started
### 1. Clone the repo
Using **Git**:
```bash
git clone https://github.com/csesoc/learning-platform.git
````
Using **GitHub CLI**:
```bash
gh repo clone csesoc/learning-platform
````
### 2. Install dependencies
CSESoc Learn uses **Yarn** for package management. **Do not use npm**.  
In the repo folder, run
```bash
yarn install
```
### 3. Install Stork
The **Stork command line tool** is required to build the search index.
```bash
cargo install stork-search --locked
````
### 4. Run the development server
Start the server using
```bash
yarn dev
````
Open http://localhost:3000 with your browser to view CSESoc Learn. You can start editing files immediately. New content is added by creating a `.mdx` file in `data` under the relevant content type subdirectory. You can invoke search by pressing the search button or pressing `Command + K`.
### 5. (If content is modified or added) Rebuild the search index
In the repo folder, run 
```bash
yarn index
```` 
to rebuild the search index. A success message will appear. Reload the page to load the new search index.

## Writing new content
CSESoc Learn uses Markdown syntax for authoring content. For a quick reference to the syntax, look [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).


