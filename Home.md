#  Construction of a composite indicator

## Problematic:

From a heterogeneous body at the level of the sources (social networking, Blog, National
Assembly speech), he had to find a model able to quantify the part of the theme 'Innovation' in
the general discourse.

From this perspective of modelling, the use of indicators appeared as justified.

### Problems encountered:

There are many tools able to synthesize an activity on social media to a group of people or
summarize the activity of a person.

Based on the innovative speech here we need to synthesize several activities to a group of
people.

So the problem of comparability of speeches on various media (Twitter, blog, National
Assembly,...) with inherently different properties.

## Definition of indicator:

### What does an indicator?

An indicator is a specific observable and measurable quantity that can be used to show the
changes achieved or progress made by a program to achieve a specific effect.

To remember at least one indicator by effect (here by component of the innovative speech).

The indicator must be focused, clear and specific.

The indicator must be defined in precise terms and unambiguous describing clearly and
exactly what is measured.

### Problems encountered for the choice of indicators:

In an ideal world, the indicators chosen for the purpose of monitoring and evaluation
activities of the program are those who are considered as being of the highest quality and
most useful.

However, in reality, many other factors may be taken into account.
For this the indicators used must be defined in clear terms


More the flag is set, less it leaves opportunities for confusion or complications later.

### What is a CLI?

![](https://github.com/gregMercier/Montaigne/blob/master/CLI.png)


An composite indicator, also called synthetic indicator, is an aggregate of valued individual
indicators.
In its simplest form, a composite indicator follows the linear representation and the example
below:

CI n is the score of the composite in the unit n ,
y in corresponds to the individual for the attribute flag i in the unit n ,
w i Specifies the weight attached to the attribute i

## Approach to construction of a composite indicator

The process of building a composite indicator is structured in 3 phases:

1. identify the components of our issue to be assessed;
2. choose individual indicators for each of these components;
3. enhance the individual indicators in an aggregative model.

## 1. identify the components of our issue to be assessed;
 **- semantics component:**

Represents the variation in time of the amount of statements in the report innovation of the
person in the sphere of social media.

**- Component Categories addressed:**

Represents the categories involved in the speech of the character political and allows to
benefit those who have a broader spectrum in their speech, in the field of innovation.

**- regularity component:**

Represented by the frequency of the innovative messages for the same category

### Problems encountered for the selection of this representative regularity component:

Bias seems to appear in various media, indeed, data from the National Assembly represent
possible interventions that on a weekly basis and not according to the desire of the political
person.


In addition, speaking time is limited based on the number of members of the Group
Assembly.

The result is that we must, beforehand, performed a descriptive analysis to see how we are
going to implement this support.

A presentation, in parallel with the barometer, data taking Assembly in its entirety is a
possibility.

**- Community component:**

Represents the involvement of the person to transmit, share innovative messages.
This component will be mainly based on a twitter activity because on facebook the notion of
love is not collected at the moment. This result in a media bias?

## Problems encountered:

Decomposed power speech innovative components was the subject of several brainstorming
session, because it does not exist to my knowledge a literature on the subject.

## 2. choose individual indicators for each of these components:

### Problems encountered:

An indicator can be of different types (average, median, percentage,...)
In our case study this indicator must transcribe an evolution in time.

For this reason, that the index of variation was chosen to model innovative speech.

An index is a statistical tool that allows to measure the evolution of a value (V) in time, from
the same reference date (= baseline).

## How calculated the index of variation?

### principle.

We choose a value of reference, called base, it is assumed equal to 100, then determines the
relative variation of the other values in the following way:

```
Index = (value/ value chosen as base value) x 100
```

Nb:

- The indices have no unity.
- Attention to the choice of the class or the base year. The choice of a value or a year of
Basic very bad (or good) values (or depreciation) other calculated indices then.
- If the value is less than the reference value, the index variation becomes less than 100 but
cannot be negative.

### The choice of the base value.

The time T0, can be used as a variable reference, its value can be either the population mean
or median (value that shares our population into 2 groups of same size)

As we have seen previously, the median allows to be more robust in the face of some extreme
values, seems more appropriate in view of the expected data.

This is a must-see in the descriptive analysis of the test database.

RQ: Assessing the median, it is necessary to sort and store more data.

## 3.enhance the individual indicators in an aggregative model.

There isn't to my knowledge of technique in this case to weigh these indicators.

However we can highlight the semantic aspect next to other aspects.

Indicator of innovation = 40% * Semantics Indicator + 30% * Indicator of category
+ 20% * Indicator of regularity + 10% * Social Indicator

It is obvious that this degree of subjectivity may be subject to discussion and needs to be
refined with tests on real data

Details of the calculation of indicators each including sub indices and their weightings:
:


```
Indicator of innovation =
```
```
40% * Semantics Indicator
(50% * Index number of messages innovative + 33% * Index number of occurences +
17% * Index Support)
+
30%
categories spectrum Indicator
```
```
+
20% * Indicator of regularity
(Cumulative mid frequencies by category between 2 innovative messages, all media
confused)
+
10% * Social Indicator
(Index of changes in the number of Retweet)
```
### the innovation indicator is a composite indicator that the sum of different indicators.

**Indicator semantics:**

- Index number of messages related to innovation (coefficient of 50%):

Represents the variation in time of the amount of statements in the report innovation of the
person in the sphere of social media.
Most of this activity, the more the person will be statements made by innovative.

* Calculation:
Either over a period between T1 and T0:

Per person and per support (Twitter, Facebook, etc.) we get the number of messages related to
innovation.

The corpus includes various media, currently 4: Twitter, Facebook, assembled national and
blogs.

For each medium, there will be an index of variation between the date T1 and T0, messages
related to innovation (all categories).

The overall index will have to synthesize these different media with them at first sight. But
what about the addition of media over time (type Instagram, Linkedin, Viadeo, Google...) and
the robustness of this average if not normal distribution?

The same problem might appear for other quantitative variables of types.

With this in mind, a descriptive analysis of the variables will be made based on tests with real
data. The normality of the quantitative variables, especially, will be tested by observation of
the graph of distribution by political figure.


In case a quantitative variable would present a non-normal distribution, we use the
median to be more representative of the distribution.

- Index number of occurrences related to innovation (factor of 33%):

Represents a political character the variation in time of the number of occurrences to
innovative character in all of the corpus of the informational sphere (social networking, blog,
informative statement).

* Calculation:

It is completely similar to the number of messages.

- Index Support (coefficient of 17%):

Represents the number of media used by the person.

* Calculation:
Over a period of time, the number of media used will be raised, then this number will be
multiplied by 100.
NB: currently the score varies from 100 to 400

Indicator categories spectrum

Represents the 'weight' of the categories involved in the discourse of the political character
and allows to benefit those who have a broader spectrum in their speech, in the field of
innovation. The indicator is calculated as the sum of the different categories among the
innovative messages, over a period of time.

* Calculation:
Periodically the cumulative sum of the categories used will be raised, any media confused,
then this number will be multiplied by 10.
Thus, for example, during a period, it is found 50 messages containing a term of cat 1, 40
messages containing a cat 2 and 10 messages containing a category 3
The score will be: 50 * 10 + 40 * 10 + 10 * 10 = 1000


## Example for the calculation of the index number of categories amongst innovative messages:

![](https://github.com/gregMercier/Montaigne/blob/master/index_number_of_categorie.png)


For a number of messages, words and time intervals between identical messages, the
cumulative sum of the different categories among the innovative messages is, for each
political figure:

Person D: 1
4 of Cat 1 3 cat 2 and cat 32 = 9 * 10 = 90

Person B 2nd
4 of Cat 1 and 3 cat 2 = 7 * 10 = 70

Nobody has 2nd ex-equo
4 of Cat 1 and 3 cat 2 = 7 * 10 = 60

Person C 3rd ex-equo
4 of Cat 1 and 2 cat 2= 6 * 10 = 60


Indicator of regularity

Represented by the time separating 2 innovative messages cumulative frequency by category
We choose to categorize the score :

Between 0 and 0.5 day the socre is 20
Between 0.6 and 1 day the score is 15
Between 1.1day and 7 days the socre is 10
Between 7.1 days and 31 days the socre is 5
Upper 31 days the score = 1

Social indicator

- Index number of retweet related to innovation:

To measure community activity, by political figure, we could do a count of its various
retweet, reply, I like about a message... innovative across all media, this periodically.

Just as the index innovative messages, the methodology will be similar, will be selected as a
basis the median at T0 in the overall number of "retweet" and it will be possible to distinguish
the brackets in a premium format.

* Calculation:

Also a count, the methodology is so similar to previously.

Nb : involvement of the person to transmit, share innovative messages will be apparently
based on a twitter activity because on facebook the notion of love is not collected at the
moment. This result in a media bias?

