# Jekyll On Ubuntu
## .bashrc

Update ~/.bashrc

```
export GEM_HOME=$HOME/gems
export PATH=$HOME/gems/bin:$PATH
```

Open a new session or update current session

```
source ~/.bashrc
```

## ruby & bundler

```
$ sudo apt install ruby bundler
````

## jekyll

```
$ gem install jekyll
```

```
$ mkdir ~/gitcode
$ cd ~/gitcode
$ jekyll new test
$ cd test
$ bundle exec jekyll serve
$ 
```
Browse to http://localhost:4000.
