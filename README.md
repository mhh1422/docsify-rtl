# MOVED: this repository is no longer maintained

**This repository has moved to Roaa's GitLab and is not maintained here anymore.**

New home: https://gitlab.roaa.tech/public-projects/docsify-rtl

The content of this branch was removed on 2026-12-21. The full history is kept in the git history of this repository and on the new GitLab home. Do not open issues or pull requests here.

(Contact: Roaa Tech.)

---

# docsify-rtl

## Install

1. Configure docsify-rtl:

    ```html
    <script>
        window.$docsify = {
            rtl: {
                body: "rtl",
                side: "ltr",
                bdo: "ltr"
            }
        };
    </script>
    ```

2. Insert script into docsify document:

    ```html
    <script src="//unpkg.com/docsify-rtl/build/index.min.js"></script>
    ```

## Usage

It will automatically changes the `body`, `side`, `bdo` directions

---

## License

This project is licensed under the [MIT license](LICENSE).  
Copyright (c) KoLiBer (koliberr136a1@gmail.com)
