### Wednesday, 25th March 2015

built basic web scrapers using BS4, looked at other possible frameworks + libraries

### Tuesday, 7th April 2015

played around with scrapy and tested different types of approaches on different websites

### Wednesday, 8th April 2015

Got a rudimentary webcrawler working to scrape data of the frontpage of the movies sub forum on the warezbb forum. it scrapes 25 pages then exits, the data it collects is Author, Last_Post_date, Title, link, replies and views

### Thursday, 9th April 2015

Improved the webcrawler to scrape data of more subforums but ran into problems with the music subforum as it has a different format to the other subforums, need to rework how my crawler not pulls data off the pages. 

## Saturday, 11 April 2015

Fixed output problem with the data being in arrays. Also did code clean up in warezbb spider. 

## Sunday, 12 April 2015 - Saturday, 27 May 2015

Spiders were improved until they were ready for proper data collections. Download delay of website was set to 4 seconds but later changed to 6 seconds due to problems that will be mentioned. 

The first test done on 6/14/2015 failed due mysterious reasons, no signs of why, only 200 pages were crawled. To improve this and stop it from happening again, i created a logging system that would keep me up to date on where the crawler is up too and also keeping track of the debug statements in a separate file so if the terminal is to crash again, i won't lose the debug statements. Second test was run in the subsequent day but failed due to the data being collected wrong on certain pages. (Title going into author name), this was a mistake in the coding side of things.

The next run also failed but due to warezbb logging out the crawler of the website and as the pages we were looking at were for users only, no data was collected. The fix to this was to add custom middleware to the crawler. The middleware was a problem because I couldn't create custom middleware for each spider but I had to create middleware that also affected Kickass crawlers. This ended up not being a large problem but a problem that had to be carefully navigated. Research was done into scrapy middleware and the solution I came up with was to catch redirects and to log the crawler in again. Also due to the way scheduling works in scrapy, I had to change the default (LIFO) to FIFO but this was abandoned later on.

A sample test was run to see if the login system would work and it was run over 2 days and was to collect 40k results. This test ended in success so I pressed again to collect all the data available to me. This ended in failure due to warezbb detecting the crawler and banning it from making requests. 

There is no simple way to fix this other than increasing the download delay but increasing the delay from 6 seconds to 20 seconds would change the timespan of the full test from a week to a month. This is infeasible and also due to the fact that it still may not work, this meant that this solution was not viable. 

The solution I picked was to create two crawlers, one crawler to collect all the thread links and then one crawler to visit those links. This solution meant that we could run the crawler in separate parts but still keep the data consistent. I have created the crawler to collect the thread links and will be creating the crawler to visit those links soon. The crawler that collects thread links collected 135146 links but this was with duplicates, removing them brought the count down to 134590.

## Sunday, 12 July 2015

Movie data is almost complete. Expected to finish in a couple of days. It is taking longer than expected due to warezbb banning my crawler more often. A fix to this issue was to decrease the block size. As well as share the load. Next goal is to collect Software links. This is expected to only take a week then onto analyzing. 