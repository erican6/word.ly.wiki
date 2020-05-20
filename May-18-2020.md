# Day 4
### What Has Gone On?
* An attempt was made to continue with the API testing starting with the synonyms of the Datamuse API
* I was barely able to write 2-3 lines before heating a huge problem
### Problems
* The problem was that the API had it's own "scammer" protection system. This system is called CORS access control. This system makes it impossible for browser to server calls to be made multiple times, thus protecting itself from bad sites that may, in essence, hack and get private information. The way around this is through server to server calls, which means I must first request to a secondary server before it contacts the Datamuse API.
### Next Steps
* The next step is to figure out how I may create this server to server call. I could use an external source or create my own proxy server (ask Mr. Hoel!)
* After that, complete the synonyms & antonyms retrieval from the Datamuse API 

THERE ARE NO PHOTOS AS REALLY, DUE TO THE CORS ERROR, THERE WAS NO PROGRESS