##  このリポジトリからプロジェクトを複製する方法

vscodeなどのコードエディタ上でcloneする。

```sh
git clone "https://github.com/ryoseigit/seitaiundo-lab-homepage.git"
```

プロジェクトディレクトリに移動し、node_modulesをインストールする。
```sh
cd [FOLDER_NAME]
npm i
```

## 🚀Astro Starter Kit: Basics

```sh
npm create astro@latest -- --template basics
```

## 🚀 Astro Project 構成

```text
/
├── public/
│   └── favicon.svg
├── src
│   ├── assets
│   │   └── astro.svg
│   ├── components
│   │   └── Welcome.astro
│   ├── layouts
│   │   └── Layout.astro
│   └── pages
│       └── index.astro
└── package.json
```


## 🧞 Commands


| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./public_html/`   |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

