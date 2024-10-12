*This wiki page will guide you through the entire installation process. It will **not** guide you through the deployment process.*

---

## 💻 Cloning the repo

The repository is public, so you can clone it anytime using the following command :
```sh
git clone https:///github.com/fedyna-k/polypets
```

## 🔑 Getting the development key

If you want to run or deploy the project, you will need the 256 bits key for the AES encryption that is applied to the `.env` file. This key must be stored in the `.key` file at project's root.

In order to get the key, you'll need to contact one of the maintainers of the project.

> [!NOTE]
> Getting this key means becoming a maintainer of the project.

## 🏗️ Prerequisites

You'll need to have the following programs available on your environment:
|Dependency|Version| 
|:-|:-| 
|`node`|`^22.0.0`| 
|`npm`|`^10.0.0`|

In order to have `node` and `npm` installed, you can run these following commands (you may need **sudo** rights):

**With `n` installed:**
```sh
n latest
npm install -g npm@latest
```

**Without `n` installed:**
```sh
curl -fsSL https://raw.githubusercontent.com/tj/n/master/bin/n | bash -s latest
npm install -g npm@latest
```

## 📁 Installing all dependancies

To install all the dependancies, simply run:
```sh
npm install
```

## ⚙️ Building project parts

If you want to build everything, you can run the following script:
```sh
npm run build
```

You can also run part of the project:
|Part|Command|
|:-|:-|
|App|`npm run buildApp`|
|Tools|`npm run buildTools`|

You are now ready to run the app!