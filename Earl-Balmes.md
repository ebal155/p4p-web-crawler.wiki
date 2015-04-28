### Wednesday, 25th March 2015

looked into parsing libraries, resolved an issue with making a request to kickass (the requested html page was in bytes so had to decompress and decode it)

### Thursday, 25th March 2015

played around with scrapy -- things I had to install to use scrapy were pywin32, service_identity (pip), python27 (only works on 2.7 atm). Configuration took ~1hr

Managed to scrape all the titles and corresponding links in movies front page of kickass and then saved in a json file.
Code seems to be a lot cleaner compared to BS4, might be worthwhile. Also there’s probably a lot more documentation (looks nice too) 

### Thursday, 9th April 2015

Made another test crawler that parses all the relevant information from a random page in kickass.to

### Friday, 10th April 2015

Modified crawler to scrape data from multiple pages of list of movies

### Monday, 27th April 2015

Added some more fields to scrape in crawler

### Tuesday, 28th April 2015

Handled some exceptions during the scraping (alot of out of range exceptions)