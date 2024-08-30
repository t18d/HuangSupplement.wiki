If you prefer working from the command line, you can follow the steps below to keep the files you download to a minimum:

```bash
# Make sure you have git installed
$ git clone --single-branch --filter=blob:none --sparse --depth=1 git@github.com:t18d/HuangSupplement.git
$ cd HuangSupplement/
$ git sparse-checkout set --no-cone '/*' '!/assets/*.webp' '!/assets/*.pdf'
```
See also our [Unix tools](https://t18d.github.io/tools/) page.