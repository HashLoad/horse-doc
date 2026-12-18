---
title: Installation
type: starter
order: 1
---

# Installation

There are currently two ways to install Horse. You can install it manually, or you can use Boss, a dependency manager for applications developed with Delphi and Lazarus.

Because Horse is a modular project — you will work with several small packages or dependencies attached to your project (also called middlewares) — we recommend using Boss for the installation.

## Boss

Before continuing, you need to have Boss installed on your machine. To do that, just download the latest available version of the manager by clicking [here](https://github.com/HashLoad/boss/releases/latest).

The installation is very simple and boils down to clicking "next". When it is done, you can check that Boss was installed by running the `boss version` command in a terminal, where the result should look like the example below:

```bash
$ boss version
3.0.23
```

The next step is to initialise Boss in your application. This process is done only once per project, so that the `boss.json` and `boss-lock.json` files are created. To do that, run the following command in a terminal:

```bash
$ boss init
```

Done! With Boss initialised in your application, just install Horse with the following command:

```bash
$ boss install horse
```

Boss downloads Horse and configures your project's `Library Path` automatically. From then on, each middleware you need is one more package: `boss install jhonson`, `boss install horse-jwt`, and so on — see the [middleware catalog](middlewares/middlewares.md).

## Manual installation

Although this is not the recommended installation option, it is also possible to install Horse manually. To do that, just download Horse by clicking [here](https://github.com/HashLoad/horse/releases/latest).

If you are using Delphi, the next step is to add the `horse/src` directory to your IDE's `Library Path`, or to `Project > Options > Resource Compiler > Directories and Conditionals > Include file search path` of your project.

In Lazarus you can add the `horse/src` directory in `Project > Project Options > Compiler Options > Path > Other unit files` of your project.

With a manual installation, each middleware must be downloaded and added to the `Library Path` separately — which is why Boss is the recommended path.

See more at: creating a [Hello world!](hello-world.md).

--8<-- "includes/abbreviations.md"
