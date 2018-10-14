Second Report

Group 2

Xinyi - Dylan - Ben

Introduction
Our project focuses on the study of music popularity mainly based on their objective attributes like their duration and their lyrics. We aim to answer broad questions about general music, artists, and album statistics as well as more specific questions about word occurence in lyrics for instance. In order to do this, we mainly rely on open music data sources like Pitchfork reviews and Spotify.


In this second phase, we used an iterative approach called requirement-based design to model our data warehouse. This method is based on the requirements to iteratively refine the facts in relation to the available data sources. This will lead us to design our extraction, transformation and loading process of the data sources which will then be loaded into a concrete data warehouse database.


All of the documentation, schemas and descriptions for is project are kept updated on this website:

https://bencrulis.github.io/BDMA_M1_Project/


Workload
We recall the typical workload our data warehouse will answer:


What’s the maximal, minimal, and average number of songs by artist, genre, years and album? We want to know if the most successful music type is associated with the productivity of the artist and the prevalence of the genre.
What’s the maximal, minimal, and average reviews score by artist, genre, year, and album? We want to know the most popular artist, the most popular album, and the most popular music genre.
What’s the maximal, minimal, and average number of words of the different featured songs? By analyzing this, we can understand how the number of words influence a song popularity.
Does the pareto principle apply to the data? We want to understand if a small portion of the artist is responsible for the creation of the majority of songs.
What are the most common words by song, genre, country and year? This will help us understand if some words are associated with popular genre.
What’s the top genre, artists and albums by country and years? From this question we can understand if in different country and in different years songs have different popularity standards.
Which genre and tags of music have more reviews than others? By analyzing this, we can find which genre attracts most criticism.
How are song influenced by their proportion of stopwords in their lyrics? We try to find out if lyrics complexity is correlated with their success.
Does the Zipf’s law apply to the data? This question will help us to understand if being already successful helps increasing popularity further.


Workload table
The workload table we established is to get a broader view about which dimension and measure is used for each query, it’s shows how each attribute is used.This table won’t show every possible queries possible in our data warehouse, but rather show how it can answer simple queries as well as a few complex ones.

         

Dimensions and Measures

Q1

Q2

Q3

Q4

Q5

Q6

Q7

Q8

Q9

Dimensions










release year

x


x

x






release decade

x


x







has lyrics



x


x



x


artist country





x

x



x

artist continent





x

x




music genre

x

x

x


x

x

x


x

music

x

x

x




x



artist

x

x

x

x


x



x

album

x

x

x



x



x

album publisher




x





x

review author


x








contributor?


x








review publication date


x





x



rank






x




rank date






x




country of rank






x




Measure










review score


x




x

x

x

x

streams








x

x

duration



x






x

#stopwords



x





x

x

#words



x


x



x

x

#unique words



x


x



x

x





Formal workload
We use these facts to describe our workload into a formal query language. This help to show how our data warehouse will be queried in the background. This is also used to ensure our workload can be performed in our database.


What’s the maximal, minimal, and average number of songs by artist, genre, years and album?
MUSIC_RELEASE[artist;].MAX(count)
MUSIC_RELEASE[artist;].MIN(count)
MUSIC_RELEASE[artist;].AVG(count)

MUSIC_RELEASE[release_year;].MAX(count)
MUSIC_RELEASE[release_year;].MIN(count)
MUSIC_RELEASE[release_year;].AVG(count)

MUSIC_RELEASE[music_genre;].MAX(count)
MUSIC_RELEASE[music_genre;].MIN(count)
MUSIC_RELEASE[music_genre;].AVG(count)

MUSIC_RELEASE[album;].MAX(count)
MUSIC_RELEASE[album;].MIN(count)
MUSIC_RELEASE[album;].AVG(count)

What’s the maximal, minimal, and average reviews score by artist, genre, year, and album?
MUSIC_REVIEW[artist;].MAX(count)
MUSIC_REVIEW[artist;].MIN(count)
MUSIC_REVIEW[artist;].AVG(count)

MUSIC_REVIEW[release_year;].MAX(count)
MUSIC_REVIEW[release_year;].MIN(count)
MUSIC_REVIEW[release_year;].AVG(count)

MUSIC_REVIEW[music_genre;].MAX(count)
MUSIC_REVIEW[music_genre;].MIN(count)
MUSIC_REVIEW[music_genre;].AVG(count)

MUSIC_REVIEW[album;].MAX(count)
MUSIC_REVIEW[album;].MIN(count)
MUSIC_REVIEW[album;].AVG(count)

What’s the maximal, minimal, and average number of words of the different featured songs?
MUSIC_RELEASE[lyrics;].MAX(words)
MUSIC_RELEASE[lyrics;].MIN(words)
MUSIC_RELEASE[lyrics;].AVG(words)

What’s the top genre, artists and albums by country and years?
MUSIC_RANKING[music_genre,country;].MAX(count)
MUSIC_RANKING[artist,country;].MAX(count)
MUSIC_RANKING[album,country;].MAX(count)

Which genre and tags of music have more reviews than others?
MUSIC_REVIEW[genre;].MAX(count)


Facts schema and aggregation matrices
We chose two facts as the basis for our data exploration. We emphasize the difference between a song, which contains lyrics, with musics, which isn't necessarily associated to some lyrics.

For each fact, we describe the event it represents, provide a schema with its dimensions and measures.

We also describe the aggregation matrix which shows how roll-up operations can affect measure aggregation. We then finally represent how each fact attribute is mapped to a database table attribute.

We propose three main facts for our study, Music Release, Music Review and finally Music Ranking.


The first fact represent the publication of a song.



The second fact represents a review given for a music by a reviewer on a given date.





The third fact represents a rank based on view count given to a music on a given date in a given country. Streams represents the total number of times the music was streamed at this date.




We then describe the mapping between our facts attributes and table attributes:








Database Modeling
Database Schema
        

Attribute description
Here we describe the main attributes of our final database. These will be studied in the context of our exploration and in our reports. All the attributes with the id prefix are integer uniquely identifying their respective object. The only exception is spotify_id which is a text ID, uniquely identifying a music in the Spotify website.These attributes are given a description, a type with their constraints and their type as well as an example value.                                                      

Attribute or Table name

description

constraints

example value

type

Music





title

name given by the Artist of the track

not null

king of the road

text

release_year

year of a music publication

not null

2015

integer

release_date

date of a music publication

can be null

06-03-2014

date

duration

length of the music playback in seconds

duration > 0, can be null

234.24

real

Lyrics





lyrics

text used by the singer(s) of the music

not null

Around the world...

text

LyricsWordCount





word

a lowercase word

not null, not empty

the

text

is_stopword

tells if the word is meaningful or not

not null

false

boolean

occurrence

number of occurrence of the word appearance in the lyrics

not null, occurrence >= 0

23

integer

Genre





genre

song classification as established by the users or artist

can be null

rock

text

Artist





name

individual artist name or a band name (multiple persons)

not null

roger miller

text

Album





title

name of a collection of song published by an artist or a band

can be null

mezzanine

text

publisher

publisher of the song or album (also known as label)

not null

virgin

text

Review





author

author of the review critique and score

can be null

zoe camp

text

critique

text critique of a particular album by a reviewer

not null


text

date

date of the review publication

not null

03-02-2016

integer

score

rating of the album on a ten-point scale, associated with a review critique

0.0 < score < 10.0

7.3

real

SpotifyID

This table aims to provide the conversion between our music ids and Spotify ids




spotify_id

A Spotify ID used in their database

not null


text

SpotifyRank





position

position of a song in the top charts

can be null

53

integer

date

year of rank among an album or a song

can be null

2016

integer

streams

total number of times the music was streamed (view count)

not null

3068

integer

Country





name

name of a country

not null

France

text

country_code

2 letters, country code of the location of the chart extraction

not null

FR

text

currency

Name of currency

can be null

euro

text

is_developed

Tells if the country is considered to be developed

can be null

true

boolean

Language





name

name of the language

not null

french

text




Data dictionary
Here we describe the different attributes used for aggregations (dimensions) and numerical analysis (measures). We also show which attribute is optional, which means the value can be missing from the data.

                                                     

Attribute

Description

Measure

Dimension

Optional

duration

length of the track playback in seconds

yes

no

yes

lyrics word count

number of words in the lyrics of the song

yes

no

no

lyrics stopword count

number of meaningless words in the lyrics. For instance: "the", "it", "or"...

yes

no

no

lyrics unique word count

number of unique, non stopwords words in lyrics

yes

no

no






music_id

Unique music id

no

yes

no

music title

Name given to the music by the artist or band

no

no

no

genre

classification of the music, can be multiple

no

yes

yes

has lyrics

Boolean. True if the music possess known lyrics

no

yes

no

lyrics

Text of the lyrics of the song

no

no

yes

release year

Year of the music release, same as the album

no

yes

no

decade

time aggregation

no

yes

no






album_id

unique album in which a music was released

no

yes

yes

album title

Title given to the album by the artist or band

no

no

yes

publisher

name of publisher of the album

no

yes

yes






artist

Name of the artist or band. Considered unique

no

yes

no

artist country

country of origin of the artist or band

no

yes

yes

continent

country aggregation

no

yes

yes






review author

Name of the review author, considered unique

no

yes

no

contributor

Boolean. True means that the review author was external to the review website or unknown

no

yes

yes

review score

Score between 0 and 10 given by the reviewer

yes

no

no

