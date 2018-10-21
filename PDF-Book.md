## Check Formatting 

Install the markdown lint tool and clean up the MD files.

For example (from the "book" directory):

```
echo "gem: --no-document" >> ~/.gemrc
gem install mdl
find .. -name '*.md' | xargs /var/lib/gems/2.3.0/gems/mdl-0.4.0/bin/mdl
```

Go through the output and address the formatting issues.

## Generate Book in PDF Format 

* To omit MD files from the book, edit the exclude list in the file "book/makebook.py"
* Run the makebook.sh script to generate the PDF.
* The md2pdf tool is still python2 but the rest if Python3

```
/usr/bin/python3 make_book.py

    _                _                             _    _                 _    
   | |__   __ _  ___| | _____ _ __  ___ ___   ___ | | _| |__   ___   ___ | | __
   | '_ \ / _` |/ __| |/ / _ | '__ / __/ _ \ / _ \| |/ | '_ \ / _ \ / _ \| |/ /
   | | | | (_| | (__|   |  __| |  | (_| (_) | (_) |   <| |_) | (_) | (_) |   < 
   |_| |_|\__,_|\___|_|\_\___|_|   \___\___/ \___/|_|\_|_.__/ \___/ \___/|_|\_\
	                                                                               
Erase all cached deps and files? (takes longer (y/n)) y
Found package: python3-venv
Successfully generated Markdown file
Collecting virtualenvwrapper
Building PDF...
/home/thedevilsvoice/workspace/1337-Noms-The-Hacker-Cookbook/book/frank.css

Success!
```