＃　deploy
1. pip3 install ghp-import **(only once)**

2. simiki g (generate changed page to html)

3. ghp-import -p -m "Update output documentation" -r origin -b gh-pages output


# debug
simiki p (start a httpserver to preview)