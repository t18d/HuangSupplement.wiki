If you prefer working from the command line, you can follow the steps below to keep the files you download to a minimum:

```bash
# Make sure you have git installed
$ git clone --single-branch --filter=blob:none --sparse --depth=1 git@github.com:t18d/HuangSupplement.git
$ cd HuangSupplement/
$ vim supplement.csv
```

&emsp;\* On shallow clone, see [allow cloning a repository "shallowly"](https://lore.kernel.org/all/Pine.LNX.4.63.0610302009160.26682@wbgn013.biozentrum.uni-wuerzburg.de/) ([Schindelin](https://git.github.io/rev_news/2018/05/16/edition-39/#:~:text=spotlight)).

&emsp;† On partial clone, see [RFC Partial Clone and Fetch](https://lore.kernel.org/git/1488999039-37631-1-git-send-email-git@jeffhostetler.com/) ([Hostetler](https://git.github.io/rev_news/2019/06/28/edition-52/#:~:text=spotlight)).

&emsp;‡ On sparse-checkout, see [[RFC] New sparse-checkout builtin and "cone" mode](https://lore.kernel.org/all/pull.316.git.gitgitgadget@gmail.com/) (Stolee).

&nbsp;  
Use [Clever/csvlint](https://github.com/Clever/csvlint) to lint the files you’ve edited before staging.

See also [git Primer](https://github.com/t18d/HuangSupplement/wiki/git-Primer) and our [Unix tools](https://t18d.github.io/tools/) page.