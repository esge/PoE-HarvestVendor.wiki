 # Plans

## Next minor update


## Next major update




## Next nobody knows update / Things to look into and consider
  - [ ] WTB section
    - freetype or set options ?
    - count worth it? how often will ppl WTB more than 1 of the same?

  - [X] ~~Making rows a little more compact~~ 
    - ~~32 chars is max that fits in a row in search results when using monospace~~
      - ~~looks like about the same when not using codeblock~~
    - ~~longest craft name now 40 (without formatting, count, lvl or prices)~~
    - ~~shortest 11~~
    - ~~even at really cut down formatting + count + lvl (not including price text), it will eat 11 chars~~
    - ~~as it stands 90 out of 138 crafts are longer than 21 chars~~
    - **CONCLUSION: i dont believe its reasonably possible to shorten crafts that much without compromising readability for the average player**

  - [ ] Look into multiple language support
    - for UI
    - for ingame (no promises)
    - Note: output message will still be english
 
 - [ ] make the UI look good, colors and shit  

***
 - [x] ~~Logging~~
    - ~~Log sold crafts in some way~~
    - ~~Will record craft as sold if you hold shift while clicking delete~~
    - ~~will log it in a csv format~~
    - ~~wont log lvl of the craft~~
    - ~~if the count is more than 1, shift click delete button will reduce count by 1 and log it~~
    - ~~possible format:~~
       ~~date;time;selected league;craft;price~~
 - [x] ~~Add to UI - a Sum of prices of crafts loaded in (if they have price set)~~
 - [x] ~~Move "Add from last area" next to "Add crafts"~~
 - [x] ~~Small tutorial wizard on first launch (and button to show it again)~~
 - [x] ~~Don't show < > if there is no price set~~
 - [x] ~~checkbox for Custom message box,~~ 
   - ~~so you dont have to delete it if you just want to not show it right now~~
 - [x] ~~Non Codeblock => Non Color formatting - so Discord highlights text on search~~
 - [x] ~~Settings page~~
   - [x] ~~pick your own hotkeys~~
   - [x] ~~move monitor selection here~~
 - [x] ~~Change checkboxes to buttons that clear that row~~  
 - [x] ~~divorce level from the craft string so i can group all crafts that are lvl 76+~~ 
 - [x] ~~local price storage~~  
 - [x] ~~Figure out how to make it work on non main monitors (either run across all screens, or add monitor selection)~~  
