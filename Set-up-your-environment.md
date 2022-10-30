This repo contains all the tools you need to start hacking on the T&C website from your very own computer. All you need is an editor, a [pnpm](https://pnpm.io/) installation, and a real good attitude!

## Clone the repository

To start working with T&C on your machine, you need to clone the repository. Run the following command to

> **Note**: Make sure you have [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) installed

```bash
git clone https://github.com/TechAndCoffee/techandcoffee-site
```

This downloads the source code into a folder named `techandcoffee-site`. Change to this directory to run the following commands.

```bash
cd techandcoffee-site
```

## Install pnpm

To get started you need to install pnpm. pnpm is the package manager we use to manage our Javascript packages. Follow [pnpm's instructions](https://pnpm.io/installation) to install it on your system.

## Install project dependencies

Once you've installed pnpm, you can simply run the following in the root `techandcoffee-site` folder to install the project's dependencies:

```bash
pnpm i
```

pnpm will take care of the package dependencies and get everything up-and-running.

## Start hacking on the site

If you want to start making changes on the site, you can launch it in `dev` mode for a live preview:

```bash
pnpm dev
```

This launches the site at `http://localhost:3000`. You can visit this page in your browser and watch the page update as you save your changes!