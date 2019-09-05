You may have noticed that in our style guidelines, we expressly forbid the use
of tabs in our code. There are a number of reasons why this is the case, but
[here's one reason](https://stackoverflow.blog/2017/06/15/developers-use-spaces-make-money-use-tabs/).
Perhaps more pertinent for you, using spaces over tabs means *you won't lose
style points for that*.

Unfortunately, by default Vim puts in a tab whenever you press Tab on your
keyboard, which as you may imagine gets annoying. Fortunately we can configure
Vim to not be stupid.

## Editing your `vimrc`
To do this, simply open your `.vimrc` file:
```bash
vim ~/.vimrc
```
And add the following lines:
```vim
set tabstop=4
set softtabstop=4
set shiftwidth=4
set expandtab
```

Note that the above will replace your tabs with **4** spaces. If you wish, you
can change that number to the number of spaces you want. Just be reasonable,
please.
