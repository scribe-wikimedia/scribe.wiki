### Monday 27/07/2020
- [ ] add the references missing or empty title issue on phabricator
- [ ] clean the code and write a guideline for deployment
### Wednesday 15/07/2020

collect domain information:
```
Brazil library --> reference table --> all refs about brazil  -- > for each ref trim using function --> (cnn.com lang=ca)--> go to domain table --> domain=cnn.com & lang=ca ---> credibility score for each reference --> return this to the front end.
```
- [ ] drop en_title  from the domain table 
- [ ] add domain language into the domain table 


Redlinks: 
- [ ] lucie will fix the wikis
- [ ] eugene fix the title , query references using wd_q_id 



### Wednesday 1/07/2020

- [ ] add the new all references to the references table export. 
[Arabic](https://github.com/scribe-wikimedia/research/blob/master/references/wikidata-glam/arabic/bing-all-ar-references.json) [Catalan](https://github.com/scribe-wikimedia/research/blob/master/references/wikidata-glam/catalan/bing-all-ca-references.json)
- [ ] check that new articles with new references are working on the test wiki 
- [ ] take the domain information files [Domain information files](https://github.com/scribe-wikimedia/research/tree/master/references/credibility) convert them to tables and add them to the DB. 
- [ ] give a function(url) -> retrieve the information about the domain from the url and add this the reference and send to the front end.
```
from urllib.parse import urlsplit
def get_base_url(url):
    try:
        netloc = urlsplit(url).netloc
        if netloc.startswith("www."):
            netloc = netloc.replace("www.","")
        return netloc if len(netloc) > 0 else None
    except:
        print("cannot get base url for {}".format(url))
        return None
```
 
- [ ] we discuss how to display the domain credibility information. 

### Thursday 22/05 
 - @from past week: Talk with Carolyn how to preview the URLs how to encourage the user to interact with it, how to display the domain credibility information.
 - How to get the current cursor position
 - change Add -> Add again once clicked not after clicking right and left in the references box
 - (lowest prior.) If it is possible to provide the Scribe mode as a mode that you can enable/disable anytime. 

@lucie-@hady:
 - look into Wikidata items from domains 
@hady:
 - prepare SQL query to inject the new references
 - drop Carolyn an email.

### Thursday 07/05 
Pau's recommendations:
 - Adding context to the arrow, tool tip, Icon, text next to it without being too intrusive. 
 - loading button after clicking on "new sections ?"
 - Adding new line after insertion of each new section 
 - Add space and capture cursor after each ref. suggestion
 - insert ref. in the cursor position rather than the end of the document 
 - Talk with Carolyn how to preview the URLs how to encourage the user to interact with it, how to display te domain credibility information.
 - The "add" action can become "add again" if already present.
 - I expected the left arrow to be disabled for the first reference, otherwise it seems there is one before it.
Progress:
 - Lucie working on Scribe on the Hackathon
 - Eugene expand and collapse
 - Eugene, will be mainly working on scribe in the hackathon and helping others
 - Eugene GSoC started! 

### Friday 01/05
 - Chatting about labour day :smile_cat:
 - Insert reference at the cursor position  
 - References box is editable 
 - Reference box on top vs on bottom (we keep it on the bottom)
 - Collapse and show section suggestion box
 - Cleaning the code / further coding the mobile interface
 - Take time to clean the code and rest a bit
 - If there's extra time Eugene starts with the statistics 
 - @hadyelsahar Send the UX team/Pau the desktop and mobile videos
 - Create a template for demos and recontact the communities 

### Thursday 23/04
 - Demo for the interface 
 - Deploy to test wiki as a new gadget Scribe, v2. 
 - If there's extra time Eugene starts with the statistics 
 - I'll check with Lucie to add the new articles and the reply from the community.
 - When Eugene get access to the test, Eugene will create a video with the desktop interface and then we send it to the WMF UX team asking for feedback. 

### Sunday 19/04
 - new mobile interface with the recommended flow from the WMF meeting.
 - to see if possible how to make the new design on desktop as gadget

### Thursday 09/04
 - Scribe works now as a Module in the mobile front end. 
 - Extension vs Module (we stick for gadget for the moment)
 - Eugene send me a video  of the demo to add in the monthly report 
 - Lucie and Hady meeting to discuss injecting new references to Scribe
 - Need for search for a new language to deploy to .
 - Eugene assessing the a new scribe work flow as suggested https://phabricator.wikimedia.org/M299/1013/


### Monday 06/04
 - Re-Install Media wiki 
 - Mobile view doesn't allow loading of gadgets 
 - Moving scribe gadget to an extension / extension to a module
 - @Eugene: The date format: January 2, 2015
 - Playing around until Thursday and plan ahead from Thursday. 

### Thursday 26/03
 - 1st Eugene take a week to get back to us about how to activate the mobile interface
 - Lists of red-links as an entry point to scribe. As article creation is not possible through search.
 - Signing edit summaries with "Article created by scribe" 
 - Collecting statistics when a user click "done". 

### Thursday 13/03
 - prepare a document, about meeting with mobile team 
 - add hover back to the text editor after clicking the + button. 
 - add a phabricator ticket about the counter when the reference text is removed from scribe text editor.  
 - Hady: close open tickets
 - Mobile: how to implement for m.wikipedia.org
 - set a meeting on tuesday 7pm, about mobile team meeting and what questions we are going to ask. 
 - RTL: @hady will Amir to send the link for the RTL wikipedia.
 - web scraping php scraping tool, custom tool.  
### Thursday 05/03/2020
 - Hady: Close bugs of Eugene
 - Eugene: has to cover more mobile devices for testing, design for mobile
 - You can only edit Wikipedia articles, there is no way to create new articles. 
 - Do they not show it because they don’t want people to spam? Because it’s not openly motivated 
 - Visual editor is similar on mobile? 
 - Replace the button scribe popup 
 - Testing the RTL functionality and make it work on the test wiki
 - Add the title from the database check if the databaset has a title field  
 - Redisign the reference box to allow more text (phab. Ticket ) 

### Wednesday 22/1/2020
- Lucie and Hady: finish the draft and send
- Eugene: debug test wiki
  - Clicking the plus button doesn't work
  - References templates don't render correctly
  - section navigation halts 
  - later on: add reference section automatically through scribe when done is clicked


### Thursday 16/1/2020
- Show corresponding references with respect to each section 
- Eugene: 2 videos one for Arabic and one for Catalan 
- Hady: email test Wikipedia guys 

### Thursday 9/1/2020
- Lucie and Hady injecting articles in the database
- Eugene fixing refs template to include template attributes 
- User language vs Wiki language 
- Citation extension 
- The mid-term report is 27th Jan. 

### Friday 03/1/2020
- Eugene: citations in the page without footnotes (need to contact the VE fellows) 
- Lucie: examples in Ar and Ca GLAMs are done and will be injected to the DB
- Hady: Section structure code almost automated 
- Lucie: request for an extension 
- Hady & Lucie: write the report and inject articles to the database
- 

### Thursday 09/12/2019
Eugene: citations in VE:
	- added the queries from the DB for the meta-information over the sources
Hady installed MediaWiki with Scribe:
	- Problems with versioning, getting a zipped version, for VE code etc. 
	- More testing for Scribe so we can run it smoothly anywhere
Lucie:
	- Inject manually created references in DB
	- Phabricator ticket: Labels that don't have a translation in target language, need translation for the DB article_name field

- Translations of the buttons etc will follow content language, not userlanguage for now
- Translation of the buttons etc --> most Gadget have the translations on the top of the file, so we will follow this standard
- Gadget deployment: will need admin access to write some pages

### Tuesday 17/12/2019

- Done button implementation, sandbox - page 
- References click get it to work
- The message of "Scribe is not supporting this article yet" 
   - @how to know that this article is not in the database
- Follow up with Chris Schilling about test wikipedia

### Thursday 5/12/2019

- Starting a test wiki and continuously update the gadget, ( we need contact with admins of the test Wikipedia)
- one done button that previews in VE and then after clicking done you chose in sandbox or mainspace
- Create a new article with "Test" to fire the gadget
- getting the reference the blue button is clicked (look into proving it)
- Contact Andy Mabbet for admin rights and/or installing the gadget
 
### Thursday 28/11/2019

- How to make a user-script to a gadget
- issues on the client-side (Eugene wants to fix UI issues)
- Discuss how [VE interacts with wiki once "done" pressed](https://phabricator.wikimedia.org/T239444)
- Documentation of database/service ([Discuss over phabricator](https://phabricator.wikimedia.org/T239443) / push to github) 
- Review 6th of Jan. would be nice to have a demo by then 
- Take screenshots of the interface regularly

### Thursday 21/11/2019 

- Database 
- Setup a server on tool forge 
- Internationalization 
- Take screenshots of the interface regularly
- Reference Section 
- Adding references by pasting wiki code 
