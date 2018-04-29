Welcome to the 1337-Noms-The-Hacker-Cookbook wiki!

Try to use the #hackercookbook hashtag when tweeting about recipes and such. This is so we can find things later. 

## Check Formatting 

Install the markdown lint tool and clean up the MD files.

For example (from the "book" directory):

```
echo "gem: --no-document" >> ~/.gemrc
gem install mdl
find .. -name '*.md' | xargs /var/lib/gems/2.3.0/gems/mdl-0.4.0/bin/mdl
```

Go through the output and address the formatting issues.

## Generate Book in .md Format 

* To omit MD files from the book, edit the exclude list in the file "book/makebook.py"
* Run the makebook.sh script to generate the PDF.
* The md2pdf tool is still python2

```
/usr/bin/python3 make_book.py
```
