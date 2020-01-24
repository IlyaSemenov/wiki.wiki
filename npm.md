# Publish a new Node.js/Typescript project at NPM

Create a new Github repo and clone it:

```bash
git clone git@github.com:IlyaSemenov/foo.git
```

Create `.editorconfig`:

```editorconfig
root = true

[*]
end_of_line = lf
insert_final_newline = true
charset = utf-8
indent_style = tab
indent_size = 2

[{*.json, *.md}]
indent_style = space
```

Create initial `package.json`:

```package.json
{
  "name": "foo",
  "description": "",
  "version": "0.0.0-development",
  "repository": {
    "type": "git",
    "url": "https://github.com/IlyaSemenov/foo.git"
  },
  "author": "Ilya Semenov",
  "license": "MIT",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "source": "src/index.ts",
  "files": [
    "src/**",
    "dist/**"
  ],
  "scripts": {
    "test": "tap 'test/**/*.test.js'",
    "build": "rollup -c",
    "prepublish": "npm run build",
    "lint": "eslint --fix '**/*.{js,ts}'"
  },
  "tap": {
    "coverage": false,
    "node-arg": [
      "-r",
      "dotenv/config",
      "-r",
      "tsconfig-paths/register"
    ],
    "test-env": [
      "TS_NODE_TRANSPILE_ONLY=1",
      "TS_NODE_COMPILER_OPTIONS={\"module\":\"commonjs\"}"
    ]
  },
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
    }
  },
  "lint-staged": {
    "*.{js,ts}": [
      "eslint --fix"
    ]
  },
  "commitlint": {
    "extends": [
      "@commitlint/config-conventional"
    ]
  }
}
```

Install deps:

```bash
yarn add --dev \
  @commitlint/cli \
  @commitlint/config-conventional \
  @typescript-eslint/eslint-plugin \
  @typescript-eslint/parser \
  @wessberg/rollup-plugin-ts \
  eslint \
  eslint-config-prettier \
  eslint-plugin-prettier \
  eslint-plugin-simple-import-sort \
  husky \
  lint-staged \
  prettier \
  rollup \
  rollup-plugin-cleaner \
  semantic-release \
  tap \
  typescript
```

Create `prettier.config.js`:

```js
module.exports = {
  "semi": false,
  "trailingComma": "all",
  "useTabs": true,
}
```

Create `.eslintrc.js`:

```js
module.exports = {
  root: true,
  extends: [
    "plugin:@typescript-eslint/recommended",
    "plugin:prettier/recommended",
    "prettier",
    "prettier/@typescript-eslint",
  ],
  plugins: ["simple-import-sort"],
  rules: {
    "no-debugger": process.env.NODE_ENV === "production" ? "error" : "off",
    "prettier/prettier": "warn",
    "simple-import-sort/sort": "warn",
    // Our code style for now - not sure how to improve
    "@typescript-eslint/camelcase": "off",
    "@typescript-eslint/explicit-function-return-type": "off",
    "@typescript-eslint/explicit-member-accessibility": "off",
    "@typescript-eslint/no-explicit-any": "off",
    "@typescript-eslint/no-non-null-assertion": "off",
    "@typescript-eslint/no-object-literal-type-assertion": "off", // See https://github.com/bradzacher/eslint-plugin-typescript/issues/286
    "@typescript-eslint/no-parameter-properties": "off",
    "@typescript-eslint/no-unused-vars": ["error", { argsIgnorePattern: "^_" }],
    "@typescript-eslint/no-use-before-define": "off",
  },
}
```

and `.eslintignore`:

```bash
echo '!.eslintrc.js' > .eslintignore
```

Create `rollup.config.js`:

```js
import ts from "@wessberg/rollup-plugin-ts"
import cleaner from "rollup-plugin-cleaner"

export default {
	input: "src/index.ts",
	output: {
		file: "dist/index.js",
		format: "cjs",
		sourcemap: true,
	},
	plugins: [cleaner({ targets: ["./dist/"] }), ts()],
	external: ["lodash"],
}
```

Create `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "esnext",
    "moduleResolution": "node",
    "declaration": true,
    "strict": true,
    "lib": [
      "es2015",
      "DOM"
    ],
    "allowSyntheticDefaultImports": true
  },
  "exclude": [
    "dist"
  ]
}
```

Put sources to `src/index.ts`, then test the build with:

```bash
yarn build
```

Setup semantic-release and CI/CD:

```console
# yarn global add semantic-release-cli
❯ semantic-release-cli setup
? What is your npm registry? https://registry.npmjs.org/
? What is your npm username? ilyasemenov
? What is your npm password? [hidden]
? What is your GitHub username? IlyaSemenov
? What is your GitHub password? [hidden]
? What CI are you using? Circle CI
? What is your CircleCI API token? xxxxx
? Do you want a `config.yml` file with semantic-release setup? Yes
```

Fix `.circleci/config.yml`:

```yaml
version: 2
jobs:
  build:
    docker:
      - image: 'circleci/node:latest'
    steps:
      - checkout
      - run:
          name: install
          command: yarn
      - run:
          name: release
          command: yarn semantic-release
```

Fix `package.json`, remove `"semantic-release": "semantic-release"` from `"scripts"`.

Create `README.md`:

```md
# package-name

Introduction.

## Install

...
```

Create `.gitignore`:

```
/dist/
/node_modules/
```

Commit:

```bash
git add .
git commit -m "feat: initial release"
git push
```
