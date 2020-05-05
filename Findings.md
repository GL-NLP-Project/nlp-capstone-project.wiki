##  Milestone 1: Pre-Processing, Data Visualisation and EDA


### * Exploring the given Data files 
1. Explored the csv file Tickets.xlsx in excel using Data filters to find Blanks(missing values) in different columns.
2. 8500 documents/records/datapoints with 4 columns. 
3. Columns "Short description" has 2 Blanks and column "Descrition" has 1 Blank.
4. Columns "Short description" & "Description" would need text cleanup as it has many special characters.


**Note**: Text cleanup needed - Need to figure out best way to do so,keras tokenizer ? manual cleanup ?

Sample Data:

rodnc', 'ansprechpartner', 'r.', 'wunthyder', 'ç”µè„‘æ—\xa0æ³•æ‰“å¼€ç½‘é¡µã€‚å¼\xa0å·¥æ‚¨å¥½ï¼\x81', 'æˆ‘çš„ç”µè„‘è¿žæž¥å…¬å\x8f¸ç½‘ç»œæ—\xa0æ³•ä½¿ç”¨ï¼ˆä½†', 'ç\xad‰æ\xad£å¸¸ï¼‰ï¼œä¿¡æ\x81¯å¦‚ä¸‹ï¼šï¼ˆcrmæ—\xa0æ³•ç™»é™†ï¼œvpnæ—\xa0æ³•è¿žæž¥ï¼œethicsæ—\xa0æ³•è¿žæž¥ï¼œä½†é‚®ä»¶å\x8f¯ä»¥æ\xad£å¸¸æž¥æ”¶ï¼‰', 'å¦‚ä½•è§£å†³ï¼ÿ', 'downfrom', 'mdghayi', 'redytudy', 'dhec', 'ordinate.', 'rwuqydvo', 'anecdfps', 'masters.', 'timeanti', 'override', 'nett', 'crops', 'hone', 'zdgnlqkc.zfjbpntg', 'gmnhjfbw', 'farnwhji', 'gmnhjfbw.farnwhji', 'extraïƒ\xa0delivery', 'outputïƒ\xa0', 'method.', 'kenny', 'pkj', 'prakaythsh', 'kujigalore', 'locked.windows', 'mzyejqvd', 'xzbtcfar', 'gilbrmuyt', 'deniedaccess', 'attachmentno', 'lunch.', 'bee', 'dateit', 'actively', 'callcalls', 'combxind.bvptuqxr', 'revelj', 'meetings.danyhuie', 'meetings.', 'verbindungen', 'zuhause', 'einwã¤hlen.',

### ** Understanding the structure of data**

Target column "Assignment Group" has 74 unique labels, and is heavily skewed/imbalanced w.r.t class distribution. One of the class "GRP_0" has 3976 records, this is strongly represented class. There are many other classes with have just 1 record.
Below is the glimpse of class distribution for all the classes in "Assignment Group". 

`GRP_0     3976`
`GRP_8      661`
`GRP_24     289`
`GRP_12     257`
`GRP_9      252`
`GRP_2      241`
`GRP_19     215`
`GRP_3      200`
`GRP_6      184`
`GRP_13     145`
`GRP_10     140`
`GRP_5      129`
`GRP_14     118`
`GRP_25     116`
`GRP_33     107`
`GRP_4      100`
`GRP_29      97`
`GRP_18      88`
`GRP_16      85`
`GRP_17      81`
`GRP_31      69`
`GRP_7       68`
`GRP_34      62`
`GRP_26      56`
`GRP_40      45`
`GRP_28      44`
`GRP_41      40`
`GRP_30      39`
`GRP_15      39`
`GRP_42      37`
          `... `
`GRP_36      15`
`GRP_44      15`
`GRP_50      14`
`GRP_53      11`
`GRP_65      11`
`GRP_52       9`
`GRP_55       8`
`GRP_51       8`
`GRP_46       6`
`GRP_49       6`
`GRP_59       6`
`GRP_43       5`
`GRP_32       4`
`GRP_66       4`
`GRP_56       3`
`GRP_63       3`
`GRP_58       3`
`GRP_38       3`
`GRP_68       3`
`GRP_69       2`
`GRP_54       2`
`GRP_57       2`
`GRP_71       2`
`GRP_72       2`
`GRP_35       1`
`GRP_61       1`
`GRP_64       1`
`GRP_73       1`
`GRP_70       1`
`GRP_67       1`
`Name: Assignment group, Length: 74, dtype: int64`


**Note:** For our model to learn all scenarios, and classify with good accuracy, We will need to either upsample the under-represented classes or down sample the strongly represented classes.
Can we used SMOTE ? How is upsampling or downsampling done for text data (NLP data), check on various solutions

### * Missing values in data

Missing entries in the Description columns can be dealt with concatenating the two columns. Lets concate "Short description" with "Description" column to create a third column as "Full Description", and then do a text cleanup on this column. This way we get rid of missing/blank data.
(Concatenation helps to gather more info about a Ticket and also fill up the missing data and both the columns are not blank for any given entry)

`(data.isna() == True).sum()`

`Short description    8`

`Description          1`

`Caller               0`

`Assignment group     0`

### * Finding inconsistencies in the data

### * Visualizing different patterns

1. We can create a bar plot of class distribution of "Assignment Group" column
2. We can create visualization for number of words in each document
3. Visualization of the corpus/wordcloud

### * Visualizing different text features
### * Text pre-processing

Punctuations, stopwords, 
stemming, lemmetization will help to reduce the corpus size and just keep the root words
Its important to know the capabilities of each for various cases to split on a regex and filter on a regex
1. Keras Tokenizer
2. NLTK library

### * Creating word vocabulary from the corpus of report text data
### * Creating tokens as required