### Wednesday, 25th March 2015

built basic web scrapers using BS4, looked at other possible frameworks + libraries

### Thursday, 25th March 2015

Managed to scrape all the titles and corresponding links in movies front page of kickass and then saved in a json file.
Code seems to be a lot cleaner compared to BS4, might be worthwhile. Also there’s probably a lot more documentation (looks nice too) 

### Tuesday, 7th April 2015

played around with scrapy and tested different types of approaches on different websites

### Wednesday, 8th April 2015

Got a rudimentary webcrawler working to scrape data of the frontpage of the movies sub forum on the warezbb forum. it scrapes 25 pages then exits, the data it collects is Author, Last_Post_date, Title, link, replies and views

### Thursday, 9th April 2015

Improved the webcrawler to scrape data of more subforums but ran into problems with the music subforum as it has a different format to the other subforums, need to rework how my crawler not pulls data off the pages. 