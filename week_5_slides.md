## IS52035A/IS53038A SOCIAL NETWORKS



## what can we do with TAGS data?

* TAGS Explorer: top tweeters
* TAGS Explorer: other hashtags
* TAGS Explorer: replay tweets (maybe!)
* TAGS Archive: see rate of twitter activity: can filter by time range
* TAGS Archive: filter by screen name e.g. of one of top tweeters
* TAGS Archive: see when certain terms were most popular
* Twitter: look at timeline of one of top tweeters
* would you think of them as a good source of info?

## the most retweeted tweets?

List of TAGS column names that can be included in Archive sheet
https://tags.hawksey.info/news/list-of-tags-column-names-that-can-be-included-in-archive-sheet/

https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/tweet-object

=> add retweet_count to the spreadsheet template

## showing images in spreadsheet

https://tags.hawksey.info/forums/topic/displaying-embedded-images/#post-667

	=ARRAYFORMULA(IMAGE(IFERROR
	(REGEXEXTRACT(Q:Q,"media_url.:.(http.*?).,"),"")))

## who tweets the most?

use a pivot table.

* row field = user_name
* data field = text
* COUNT not SUM

help:
* ms excel: https://www.wikihow.com/Create-Pivot-Tables-in-Excel
* libre office / open office: http://www.gotknowhow.com/articles/how-to-create-pivot-tables-in-calc-of-openofficelibreoffice

## voyant tools for text analysis

* copy 'text' column from tweeta
* paste tweets into http://voyant-tools.org/
* go to summary (bottom left): hover over ? then click on 'define options for this tool'
* on stop words, click on 'edit list': 
* add terms you want to remove e.g. the hashtag, https, t.co, rt
* top left: explore cirrus / terms / links
* bottom right: anything interesting in correlations?


## Q. What is a social network?

##  

* understand the way that social networks (as a social form) underpin the power of SNS
* identify examples of social networks in action

## What is a social network?

* we use social network to describe a platform but it's really a social formation 

* the rise of social networking sites has surfaced the fact that offline social networks are already functioning in all parts of our lives and society

## 

but this doesn't mean that nothing has changed...

## 

Who has the most connections?
Who is the most 'between'?
Who is the 'closest'?

![SNA1](images/sna-kite_flo-cut.jpg)

## 

![SNA1](images/sna-kite_flo.jpg)


## The Role of Social Networks in Information Diffusion

The Role of Social Networks in Information Diffusion https://arxiv.org/abs/1201.4145

* 253 million subjects!
* Those who are exposed to signals about friends' information sharing are significantly more likely to spread information, and do so sooner than those who are not exposed.
* weak ties may play a more dominant role in the dissemination of information online


## kinds of networks

http://www.pewinternet.org/files/2014/02/Examples-of-6-kinds-of-network-types-final.pdf

Mapping Twitter Topic Networks: From Polarized Crowds to Community Clusters
http://www.pewinternet.org/2014/02/20/mapping-twitter-topic-networks-from-polarized-crowds-to-community-clusters/

## 

![](http://d3i6fh83elv35t.cloudfront.net/newshour/wp-content/uploads/2014/02/polizered-crowd-my2k.png)

## 

![](http://newshour-tc.pbs.org/newshour/wp-content/uploads/2014/02/Tight-Crowd.jpg)

## 

![](https://familyinequality.files.wordpress.com/2014/08/graph-25487.png)


## Untangled: Social Network Analysis for Journalism

http://untangled.knightlab.com/

analyst's notebook <-> rendition flights

* it does move information out of the category of what we don't know we don't know and into the category of what we don't know but can find out. And from there, it's a whole lot easier to get it into what we do know.
http://untangled.knightlab.com/readings/how-social-network-analysis-could-change-the-future-of-reporting.html

## networks and storytelling 

Narrating Networks: Exploring the Affordances of Networks as Storytelling Devices in Journalism
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2806640

* exploring associations around single actors
* detecting key players
* mapping alliances and oppositions
* exploring the evolution of associations over time
* revealing hidden ties

## 

A list of over 40 journalism projects that use network diagrams or visualisations compiled during the abive research has been published with the article 
https://figshare.com/articles/List_of_journalism_projects_using_network_concepts_analysis_and_or_diagrams/3126523

e.g. networks of government defence contractors, political influence, real estate fraud, voting patterns, riot rumours on twitter

##  Social Network Analysis Reveals Full Scale of Kremlin's Twitter Bot Campaign 

https://globalvoices.org/2015/04/02/analyzing-kremlin-twitter-bots/

## 

<img src="https://globalvoicesonline.org/wp-content/uploads/2015/04/Nemtsov-Tweets-Bot-Network.png" />

## 

* Most of the bots follow many others, giving them each a high follower/followed count
* 87% of profiles had no timezone information and 92% no Twitter favorites. 
* in randomized sample of 11,282 Twitter users only 51% had no timezone and only 15% had no favorites
* change from Russian language to English with the single error message “RSS in offline mode”—presumably caused by a glitch in their control software

## the entities can also be textual

Wikileaks Iraq: how to visualise the text 

* http://www.theguardian.com/news/datablog/2010/dec/16/wikileaks-iraq-visualisation
* http://jonathanstray.com/wp-content/uploads/2010/12/SIGACTS-dec-2006-hi-res2.jpg


## but be careful...

* the layout of a graph doesn’t always mean something. It depends on what is being emphasized
* data visualizations are used as eye candy for capturing attention
* social network analysis is most useful for exploratory work and as an aid in communicating findings. 

## see also

* Six Provocations for Big Data. boyd & Crawford https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1926431
* annette markham: 4 blog posts http://annettemarkham.com/2011/11/from-network-analysis-to-network-sensibilities-part-i/

## 2011 Riots

* Experimental evidence of massive-scale emotional contagion through social networks http://www.pnas.org/content/111/24/8788.short
* Reading the riots on Twitter: methodological innovation for the analysis of big data http://www.tandfonline.com/doi/abs/10.1080/13645579.2013.774172

BUT...
* English riots 2011: new research shows why crowd behaviour isn’t contagious https://theconversation.com/english-riots-2011-new-research-shows-why-crowd-behaviour-isnt-contagious-83454

## scrutinizing a network of likes on Facebook 

the case of the "Stop Islamization of the World" page 

http://thepoliticsofsystems.net/2013/07/scrutinizing-a-network-of-likes-on-facebook-and-some-thoughts-on-network-analysis-and-visualization/

* clusters; anti-islam, defence leagues, israel (& tattoo)
* see networks as 'slices'
* PageRank: asymmetry of status flow
* betweenness centrality: the role of “We Stand With Israel – Siotw”

## social network analysis as discrimination?

Facebook patents technology to help lenders discriminate against borrowers based on social connections

http://venturebeat.com/2015/08/04/facebook-patents-technology-to-help-lenders-discriminate-against-borrowers-based-on-social-connections/

see also the class on algorithms



## break

![](https://media.giphy.com/media/3otPos8rtgZade3lXW/giphy.gif)

## introducing gephi

* menus on the right hand side are to calculate metrics
* those on the left hand side for visualisation
* also a bottom menu with tick boxes and sliders for labels & edges

there are many ways to analyse and visualise networks in gephi. the gephi website has some useful guides & tutorials. 

* https://gephi.org/tutorials/gephi-tutorial-quick_start.pdf
* https://gephi.org/users/tutorial-layouts/

## getting tags data in to gephi

from TAGS explorer

* append "&output=true" to the TAGS explorer url
* note may need to allow pop-ups
* copy & paste in to a text file or a spreadsheet 
* save as .csv (comma separated variable)

## import into  gephi 

* file > open
* select csv
* will see 'parallel edges detected, remember to choose a merge strategy': this should be 'Sum'

##   

view the network in 

* overview
* data laboratory
* if 'labels' is blank, use 'copy data to other column' to copy twitter handles from id to label

## menus

* the left hand menu is for appearances (including layout algorithms)
* the right hand menu is for statistics & filters (e.g. degree, clustering)
* the pop-up bottom menu is for zoom, edges & labels

## layout algorithm

* layout > force atlas 2
* if outliers, may need to select 'stronger gravity'
* if clusters are too closely packed, may need to boost 'scaling'
* hover over a node to see the connections
* right-click to 'select in data laboratory'

## background on force atlas

http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0098679

"Noack relies on the very intuitive approach of Newman [13], [14]: actors have more relations inside their community than outside, communities are groups with denser relations. Newman proposes an unbiased measure of this type of collective proximity, called “modularity”. Noack [12] has shown that force-directed layouts optimize this measure: communities appear as groups of nodes. Force-directed layouts produce visual densities that denote structural densities. "

_layouts are for visualisation, they don't represent something fundemantal about the network_

## filters

* from the right hand menu, drag the topology/degree range filter in to the queries box below
* use the slider to see if there's an underlying structure of high degree nodes

## labels

* on the bottom menu, tick the box to show the labels
* use the slider to scale. you can also change the font & font size
* in the 'appearance' menu: node > label size > attribute > degree

## clustering

* statistics > modularity class > run
* appearance > node > colour > modularity class
* change resolution in modularity class
* also change colour palette
* filter for modularity class: filter > attributes > equal > modularity class

## betweenness 

* on the right hand 'statistics' tab
* calculates 'Betweenness Centralist Distribution' (& some other metrics)
* on the left hand 'appearance' tab, choose node->size->ranking->Betweenness Centrality

## preview tab

* Tweak the appearance of your graph before exporting a publication quality image
* hit 'refresh' to see changes

## more on filters...

Gephi Tutorial: Filtering Networks 
https://www.youtube.com/watch?v=UrrWA_t1rjc

see the important nodes e.g. filters > topology > degree range 


## netvizz 

* install netvizz
* https://apps.facebook.com/netvizz/

## choose a facebook page

e.g. https://www.facebook.com/SfCKmovement/

use one of the search tools to find the page ID

* https://tools.digitalmethods.net/netvizz/facebook/netvizz/index.php?module=search
* https://lookup-id.com/

## scrape the page data

* paste the page ID in to the 'page id' box
* leave at the default 'last 50 posts'
* choose 'get full data'
* choose 'posts by page & users'

## you should see...

* "Trying to get 50 posts..."
* "Retrieved data for 50 posts.
* comments retrieved.
* Now digging for reactions (~681) and comments"

download and unzip the file

## exploring the output  

in a text editor, open

* fanspercountry
* statsperday

in a spreadsheet, open

* fullstats: view the most liked post in a browser
* comments: can you view the most commented post?

##  

for the comment, you can take the second part of the post_id number and append it to the page url for posts

e.g. if the post_id is 1423629027918603_1745244705757032 and the group is https://www.facebook.com/SfCKmovement/ paste https://www.facebook.com/SfCKmovement/posts/1745244705757032/ in the browser

## open in gephi

* open the gdf file in gephi
* check the nodes in the data laboratory; you will see that some are users and some are posts
* in 'overview', colour the nodes by type: appearance > nodes > colour > type
* which users are interacting with many posts? which with only 1 or 2? which posts had the most interactions?

## 

* in overview, hover over a popular post 
* right click, 'select in data laboratory': can you assess why it was popular?
* in statistics, run modularity with a weighting so you get 5 or less 'communities'
* colour the nodes by modularity class: does this show you anything new / potentially interesting?

##  

3rd year computing students; who is your supervisor? -deadline fri 3rd-

## 


after reading week: 
* formative exercises to develop assessments
* specific advice for computing students re: additional criteria (technical)

_use reading week to read & practice_


