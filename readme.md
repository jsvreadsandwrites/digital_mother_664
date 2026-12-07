# "A Mother is Born and We are Related."
Training a gpt-2 on my corpus of writing about parenthood. 

## Project Description
For “A Mother is Born and We are Related” I am training an open-source language model (GPT-2) on my own corpus of non-fiction writing about motherhood. I would like to create a small language model digital twin of myself, specifically as a mother, with the longer-term goal of creating an interface for which users can chat directly with this Digital Mother. I began writing about the experience of becoming a parent in 2014 with my first pregnancy. I wrote and published a blog, “The Secret Pregnancy” on WordPress and updated it at least once a week, usually more. I also began writing and publishing polished essays as a series contributor to MUTHA Magazine. The MUTHA essays include two series that document the unfolding reality of the COVID-19 pandemic in New York City, which would was one of the global epicenters of the pandemic. Those essays create a vivid primary source documentation of the gradated unfolding of lockdown, the economic shutdown, as well as of the de facto forced expulsion of mothers out of the salaried workforce when schools were not reopened. (A well-documented phenomenon born of the gendered nature of care work and the gendered wage gap between earners.) This body of work also captures both elections of President Trump, the Movement for Black Lives, and the encroaching of fascist policies into American government and life. It also captures my transformation into motherhood from the first moments of knowing I was pregnant, through two home births and through my early parenting of both my children, concluding when my second child is five years old in 2025. As a result, though this dataset is not vast, it is saturated with content that holds a great deal of resonance for thinking about the economies of care work, primary source documentation of internationally relevant events, feminism, leftist political spaces, and the lived experience of parenting in a structurally sexist society.

Fall 2026 has seen the first round of this project in which I ran the initial training of this model and created 30,000 lines of inference outputs. I treated that body of text as a traditional draft: I shaped, printed, edited, culled, and then produced a second draft of model output text in zine form. 

## Rationale
This project is part of an ongoing, multi-modal exploration of our individual relationships to our own data. I believe that as the data we create through daily digital usage becomes increasingly valuable, we become simultaneously more disconnected to that same data and the content held within it. I specifically want to examine the data we make through the lenses of intimacy, privacy, self-exposure and obscurity. 

The writing which I am using to train this model is a corpus that embodies the tensions between these lenses. I write frankly about physical and emotional intimacy, many of the gnarly details of pregnancy and birthing and parenting, as well as the relationship tensions and other realities of co-parenting. However, this writing is firmly within my practice as a memoir writer. It is a controlled self-revelation; these are words that were always intended for public consumption but part of my practice as a non-fiction writer is to choose and to craft in manner that creates a sense of intimacy between myself and my writer even as I am withholding content. I am simultaneously exposing and obscuring my true self; telling all and keeping much private. It is the truth. And it is also a curated truth entirely under my own control. 

That said, once writing (or any piece of art) is released to the world I surrender control over the received meaning. And because I published these works on-line I know that my words have already been scraped countless times to train LLM’s. My words have already been used for purposes to which I gave no express consent. 

I control when I write and lose control when I share. 

And so I want to see what happens when I give over control of my syntax and language in a controlled manner. I want to discover if there is something this model will reveal to me (or to another user) that I did not see or want to see. Does the model know more that I intended it to? Will the digital mother reveal private sentiments I had about mothering that I did not write explicitly but that it inferred from the patterns in my word choice? 

For this stage of “A Mother is Born and We are Related” (Fall 2026) I am creating the model, training it, and analyzing the outputs with conventional editing methods. For the next stage (winter and spring 2026) I am going to create a website for interacting with the model. Once that is established, I would like to do an initial round in which I ask a curated group of people who I consider my closest friends and family to interact with the model and then record their responses in a fixed questionnaire. I will explore that data with an eye for noticing their affective responses to the model and potentially to me after using it. Finally, I intend to publish the model via MUTHA Magazine and invite a wider audience to interact with it and potentially create a forum for users to share their experiences doing so. 

## Workflow
I used BeautifulSoup to scrape all my published writing about parenting from my own WordPress site and from the online literary magazine MUTHA Magazine. I collected the results and combined them into one large text file. However, this file did not work for training the model as it was processed too quickly. I then used NLTK to tokenize the file and break it into a list of 57,000 individual lines and used Pandas to create a dataframe and save those lines to a csv file. I then fine-tuned a GPT-Neo 125M model via TRL’s SFTTrainer and my own dataset creating the model I’ve dubbed “digital_mother.” I initially accessed and trained the model via Google Colab, but that limited my time to run inference, and so I downloaded the model to my personal laptop.

Once downloaded, I ran inference with the model. I decided to create an array of topics: Archetypes, Care Work, Sex & Body, Relationships, Social Justice, Identity, History, Verbs. For each I ran a set of three prompts, each yielding 20 lines of generated text. I saved the outputs in distinct .txt files, but also combined them into complete .txt, and then tokenized it by sentence and saved it as a .csv, creating a parallel corpus of "writing" from the model to parallel the initial training corpus of my own writing. This second corpus come to about 30,000 lines. 

At this stage, I started treating the model’s outputs like a writer and editor dealing with any piece of writing. I organized the outputs into like chapters, printed them out and took to them with a highlighter. From those pages, I created a second draft, this edited and formatted for a production of 9 zines, one for each broad category and one to share process notes and favorite lines. Finally, I got my hands dirty, so to speak, and assembled the zines with glue and scissors. 


## Further Uses
This dataset and model would be of use to those looking to engage with primary source content as related to parenting in a COVID epicenter and parenting during the Trump administrations. I think it also holds useful content to consider themes of feminism and sexism in the context of parenting. I would be very curious to see this dataset expanded with other personal writing about parenting during these same years, and to further finetune this model. My orientation as a thinker and parent and professional is explicitly leftist, and I think the experiences of parents invested in social justice activism and community work have been neglected in the recent years as much of our cultural focus has been spent trying to analyze the voting choices of white, Republican voters. To be transparent, I resent that focus and I think there are important questions to be asked of the experiences of those who are consistently invested in leftist, anti-capitalist world-building  when faced with a larger sociopolitical climate that is explicitly hostile to their values. I think this corpus of writing could be the seed of a larger project examining just that. Finally, there has long been scholarship examining the feminizing of the concept of the “android,” and so I am intentionally extended that feminization into the archetype of mother. I would like to see this model further developed as a way to explore this dimension of our (perceived/potential) intimacy with machine learning. 

## Files List
1.[Influences.md](Influences.md): (in-progress) Works that inspired & informed my own. 


2.[mutha_scrap_code.ipynb](mutha_scrap_code.ipynb): Code template for scraping MUTHA articles. 

3.[sp.ipynb](sp.ipynb): Scrape of my blog, "The Secret Pregnancy."

4.[text_to_sentences_final.ipynb](text_to_sentences_final.ipynb):Tokenizing the text file with NLTK.

5.[digital_mother_model.ipynb](digital_mother_model.ipynb): Model code.

5.[fine_tune2.ipynb](fine_tune2.ipynb): Initial training of my model.

6.[digital_mother_inference_sample_code.ipynb](digital_mother_inference_sample_code.ipynb): Code template for running inference with model.

7.[model_take_2.ipynb](model_take_2.ipynb): Notebook with bulk of model inference and interaction.


8.[full_text.txt](full_text.txt): All my writing compiled into one text file. 

9.[full_text2.txt](full_text2.txt): All model outputs compiled into one text file.

10.[full_text2_csv.csv](full_text2_csv.csv): All model outputs tokenized into sentences and saved as .csv

11.[full_text_csv.csv](full_text_csv.csv): The csv file of tokenized lines; 57,000 total. 


12.[contents.txt](contents.txt): MUTHA article 1

13.[compare.txt](compare.txt): MUTHA article 2

14.[birth.txt](birth.txt): MUTHA article 3

15.[porch.txt](porch.txt): MUTHA article 4

16.[days.txt](days.txt): MUTHA article 5

17.[covid.txt](covid.txt): MUTHA article 6

18.[shut.txt](shut.txt): MUTHA article 7

19.[nuclear.txt](nuclear.txt): MUTHA article 8

20.[bed.txt](bed.txt): MUTHA article 9

21.[bath.txt](bath.txt): MUTHA article 10

22.[home.txt](home.txt): MUTHA article 11

23.[sobbing.txt](sobbing.txt): MUTHA article 12

24.[bitch.txt](bitch.txt): MUTHA article 13


25.Folder: Model Outputs: Outputs from model as .txt files. 

26.[readme.md](readme.md): This file. 
