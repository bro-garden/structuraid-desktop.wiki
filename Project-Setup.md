To have a local development environment working for this repository, follow these steps:
1. Clone the repo

```bash
git clone git@github.com:PradaIng/structuraid-desktop.git
```

2. `cd` into the project folder

```bash
cd structuraid-desktop
```

3. Install Node. Any version >= 18.x should work. We suggest you use [NVM](https://github.com/nvm-sh/nvm) to install it

```bash
nvm install 18
nvm use 18
```

4. Install node dependencies

``bash
npm install --save-dev
```

5. Start app

```bash
npm start
```

## Storybook

We have our core components published on storybook. Run `npm run storybook` to start the storybook server locally. You can also check the published version if needed
https://pradaing.github.io/structuraid-desktop/?path=/story/docs-introduction--page