<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-project-project-karaoke/wiki/images/9mvZn5.png">
</p>
 <h1 align="center">ÇANKAYA UNIVERSITY FACULTY OF ENGINEERING COMPUTER ENGINEERING DEPARTMENT</h1>
<h2 align="center">A Review of Development of a Karaoke Application for Language Learning</h2>
<p align="center">
<b>Version 1</b>
<\p>
<h2 align="center">CENG 407</h2>
<p align="center">
<b align="center">Innovative System Design and Development I</b>
<\p>
<h2 align="center"><i>Development of a Karaoke Application for Language Learning</i></h2>
<p align="center">
<b align="center">Mehmet Ali Bekereci      Ege Naz ALARSLAN      Tolga KARAMAN</b><br>
<\p>
<p align="center">
<b align="center">{c1311009, c1311002, c1111029}@student.cankaya.edu.tr</b><br>
<\p>
<p align="center">
<b align="center"><i>November 27, 2017</i></b><br>
<\p>



# Abstract

This research paper about that “Development of a Karaoke Application for Language Learning” which is our senior project. This project consists of two basis stages which are background subtraction and feature extraction. Therefore, in this paper, we will give information about analysis methods which are parts of background subtraction and feature extraction after discuss definition and tools for language learning, difficulties of language learning, our aim for karaoke project, karaoke for language learning.

# Keywords:
Language Learning, Karaoke, Sound Processing, Background Subtraction, Feature Extraction 

# 1.Introduction

In our today’s world, being able to use and learn language effectively is one of great skill that any whom may have. In order to gain this skill, how early that person started studying and focusing the language is vital importance. Because of our learning and understanding natures and habits, the older we get, the longer it takes to learn language. In that case, our project aims to teach language to certain target audience by using Karaoke application. By using our Karaoke software, each child will have the ability to recognize and pronounce words in the right way by repeating and listening the songs that appropriate for their age provided by our Karaoke software. 

In this report, we discuss and explained methods and functions based on our research results about speech recognition steps and process which includes, separation of original recorded file to the music or acoustic segment file and voice segment file (background subtraction), examine the speech and analyze the voice segment file methods (feature extraction) and analysis of final data

## 1.1 Computer Assisted Language Learning

Computer Assisted Language Learning is a study field that aims to promote the educational purpose applications and methods for language learning and teaching by using computer and substantial interactive elements.  Especially, the application and study area of Computer Assisted Language Learning based on the word processing, games, multimedia CD’s, simulations, tutors as computers, problem solving, internet applications and presentation packages.

## 1.2 Karaoke for Computer Assisted Language Learning

Based on the research from Microsoft that presented by Wang et al [15], using karaoke in order to help and practice the English learners by designing with language learning model is really helpful and has satisfying results. They used same concept and format of karaoke in their research which aims to displaying sentences on the screen as person on that video says sentences audibly in order to show and teach to the English learners how to pronounce the words. 

## 1.3 The Difficulties of Computer Assisted Language Learning

Pronunciation of same word or sentence will not give same digital signals phonetic identity which is theoretical in practice, the speech-sounds produced by human beings do no more than approximate to this ideal to a greater or less degree, pitch which is perceptual property of sounds, speaker, microphone and environment. We can say that there are various sources of information in speech signals. Although this issue shows the difficulty of speech recognition, there are some techniques to extract a sequence of words from the signal.
 
The variabilities in the speech signal can be decomposed with using ANOVA (Analysis of Variance) technique. In order to analyze the TIMIT database which provides speech data for the acquisition of acoustic-phonetic knowledge and for the development and evaluation of automatic speech recognition systems, ANOVA is used. The researchers [8] mention that: “This study concluded that the inter-phoneme variability is only 34.1% of the total variability. The remaining within-phoneme variability was attributed to context variability (27.9%), variability due to the position of the frame with a phoneme (26.5%), and the speaker variability (11.6%).”

## 1.4 Our Aim for Karaoke Project 

According to the learning nature of human, understanding and using the language in daily life starts with listening and speaking especially as a younger being which is our target audience.
That’s why, the positive effect of the practice of speaking and listening the foreign language dialogs while the process of language learning continuous, is undeniable. Especially learning the pronunciation of the foreign words is possible if that person listens and speaks the language with many practice.  In that case, our project aims to make the process of language learning for kids easier by using more efficient, interactive and fun method which is singing popular English songs based on their knowledge of English with an eye-pleasing user interface.

# 2. Related Work
## 2.1 Background Subtraction Methods

We will briefly describe the background subtraction methods on audio files, advantages and disadvantages of those methods and why we should and should not use those methods in order to find a solution for our problem.

### 2.1.1 REPET (REpeating Pattern Extraction Technique)

Repeating Pattern Extraction Technique is simple path of background subtraction on the music files within a different perspective.  The main idea of this technique is using the basic principles and rules of the music efficiently and creatively. As Heinrich Schenker [17], music theorists, explain that for every song, one of the main structure in music is repetition and has a vital importance of the quality of the music analysis. To make it clear for meaning of repetition in music, almost all of the songs had built within one or more repeating structure that one of the reasons why music sounds harmonic. From this point of view, Zahar Rafii [13], declare this technique in order to find a solution on extraction on background from foreground mixture. Application areas for this technique can be listed as, active noise removal for karaoke applications, music/voice transcription, sound separation, audio post-production, and music search engine by voice recognition e.g. Based on their experiments for sets of 1000 real-life music file, this approach for background subtraction is usable and practicable for our problem.    
Advantages and Disadvantages of REPET

Advantages of this techniques can be listed as follow:
* •	Can be performed and applied very easily and swiftly compared to other background subtraction methods and techniques.
* 	From beginning to end of the usage of this technique is completely automated. Therefore, no user input needed or requested.
* 	Compared to the other techniques, REPET does not require any system training. 
*  Disadvantages of this technique can be listed as follow:
* 	Since REPET’s assumption is being presented efficient and fixed repetition pattern in each music file. However, repetitions could be also occurred intermittently or without a global or local period. In that case, this technique can create separated foreground music file within a little background sounds.
* 	This technique might not be construct a repeating mask which could be able to extract some of the dominant features of background music, such as drum sounds.
* 	Isolation of voices from the high-frequency background is failing to satisfy the expectations.

### 2.1.2 SVS-RPCA (Singing-Voice Separation from Monaural Recording Using Robust Principle Component Analysis)

SVS-RPCA implements and algorithm from Candés, Li, Ma and Wright [3] called robust principal component analysis. It assumes that the repetitive nature of the instrumental elements relegates them to a low-rank sunspace, whereas the voice is sparse and has more variation thus Huang et al. implement the robust principal component analysis technique of matrix factorization algorithm for decomposition into low-rank and sparse matrices. [1]
Advantages and Disadvantages of SVS-RPCA

Advantages of this method can be listed as follow:
* 	In order to understand, performed and future adding, training data does not need.
* 	Easy to understand.
* 	This algorithm is actually blind algorithm. Therefore, user input is not requested and give an opportunity to automatic processing.

Limitation of this method can be listed as follow:
 * Even though this algorithm is blind algorithm, setting and deciding experience and test sets are important in order to get the correct output.
* Hard to re-implement or develop in future process.

### 2.1.3 MLRR (Multiple Low-Rank Representation)

One of the biggest problem of the separation background noise is condition of the final version of the separated segments. The reason why it occurs while performing background subtraction is each song might include low-rank also. The main idea of this method is based on the layers of the music which listed as human vocal, melody line, bass line and percussion. Based on this inspection, Yi-Hsuan Yang [16], introduce the technique of understanding the outline of subspaces and then processing the data. In order to clarify the representation, he propose the idea of learning subspace structures of human voices and instrumental sounds from an assemblage of clean signals and then based on the learned subspaces, calculating low-rank representation for human voice and instrumental sounds that any song includes by using MLRR (Multiple Low-Rank Representation) and online dictionary learning in order to learning the subspaces, also. 
Advantages and Disadvantages of MLRR

Advantages of this algorithm can be listed as follow:
* 	In order to increase the percentage of the separation quality, more coaching data can be accumulating.
* 	Understanding, analyzing and recognizing simultaneously sparse for both vocal sounds and instrumental sounds is much more easier and ends with leading less errors.
* 	This method also provides way more structures compared to the other methods. 
Disadvantages of this algorithm can be listed as follow:
* 	For each song might include undesired noticeable fragment. The reason why this problem occurs is each separated sound actually a linear consolidation of the structures in the pre-learned dictionaries.
* 	It requires more computation time and applicable online dictionary algorithm.
* 	Choosing the dictionary has vital importance to describing the quality of the separation. If this part would not have done correctly and wisely, it may occur some problems such as creating instrumental part that sounds different compared to the original one.  

## 2.2 Feature Extraction Methods

There are many algorithms in literature related to feature extraction such as LPC (Linear Predictive Coding), Mel Frequency Cepstral Coefficients (MFCC), and Perceptual Linear Prediction (PLP). Most of these methods convert speech signals into perceptually meaningful parameter vectors. In this part of our report, we will briefly describe the feature extraction algorithms that applicable for our project and the pros and cons of those algorithms based on the final results.

### 2.2.1 LPC (Linear Predictive Coding)

LPC analysis is one of the most popular methods for obtaining spectral information from a speech signal and one of the coding-compression methods. The LPCC (Linear Predictive Cepstral Coefficient) method is based on transforming LPC coefficients into cepstral coefficients with Fourier transform. Therefore, in this method, firstly LPC coefficients have to obtained and then continue to perform other operations. Although there are three basic ways for solving LPC equation which is complicated such as Lattice Method, Covariance Method and Autocorrelation Method, Autocorrelation Method is commonly used.

Advantages and Disadvantages of LPC
 
LPC is widely used in speech recognition. However, LPC have some disadvantages and it reduce speech recognition system performance in practice. Cause of the underperformance of LPC, although LPC can finely-modelled the peaks in the spectrum, the pit areas in the spectrum can’t finely-modelled. In addition, there are some differences between speakers for speech in LP parameters. This issue show that underperformance of LPC in speech recognition system independent from speakers.


### 2.2.2 PLP (Perceptually Based Linear Predictive Analysis)

It is a variation of LPC and was firstly discovered by Hermansky [8] in 1990. In the PLP, a number of parameters are calculated like in LPC. PLP parameters are calculated by combining the DFT (Discrete Fourier Transform) and LP (Linear Estimation) techniques.


### 2.2.3 MFCC (Mel Frequency Cepstral Coefficient)

Process of voice recognition technology to accurately and quickly in the digital environment is quite difficult and important. The concept of sound is infinite knowledge. Analyzing and synthesizing a complex audio signal cannot be done directly. For this reason, digital signal processing such as Feature Extraction and Feature Matching has been developed. Several methods, including Linear Predictive Coding (LPC), have been evaluated to describe a straightforward and forward method for an audible signal.

MFCC is one of the most used feature extraction methods in speech recognition field. Attribute extraction is used both in the enrollment and detection phase. The purpose of extracting attributes is to summarize the amount of data, but without compromising the acoustical characteristics that define the speaker.

A linguistic message contains all the information about the property to extract the vector MFCC, human speech production and speech perception of parts of it. The severity of the human hearing system sounds MFCC and screen mimics the logarithmic perception and basic frequency and characteristics of their harmonic exclusions dependent on speaker tries to eliminate. The dynamic nature of the speech to represent, MFCC, feature vector of change over time as part of the property also includes the.

Mel Frequency Cepstral Coefficient (MFCC), is the most successful property is used in the field of Speech Processing. Speech is a non-constant signal. Therefore, normal signal processing techniques cannot be applied directly People working on this area discovered that if the speech signal is observed using a very small duration window, the speech content in that small duration appears to be more or less stationary. This brought the concept of the processing as soon as possible. In this technique, a small-time window for processing at a time (for example 25 mil seconds) can be considered. This is called a small-time frame. To process window, shift all the talk portion called equal steps, you must continuously move from the beginning to the end of the segment. Determined the code that you have the frame size and frame based on spatial value, gives you M frame.

Advantages and Disadvantages of Mel-Frequency Cepstrum

Characteristics: Used for speech processing tasks. Mimics the human auditory system. Mel frequency scale: linear frequency spacing below 1000Hz & a log spacing above 1000Hz.
Advantages: The recognition accuracy is high. That means the performance rate of MFCC is high. MFCC captures main characteristics of phones in speech. [10] Low Complexity. Located in logarithmic frequency bands as the human system unless MFCC reaction from other systems closer. [7]
Disadvantages: In background noise MFCC does not give accurate results. The filter bandwidth is not an independent design parameter. [10] Performance might be affected by the number of filters. MFCC values are not very robust in the presence of noise, Splicers, and therefore, to reduce the effect of noise speech recognition systems it is common to normalize the values. [7]

# 3. Conclusion

In the literature review for our senior project that is “Development of a Karaoke Application for Language Learning”, we found two basis methods for analysis such as background subtraction and feature extraction. We choose REPET method for background subtraction because of that applying of this method is easy and the success rate is high. Also, MFCC is appropriate method for feature extraction. Because of the accuracy in speech recognition is high, the performance of this method is high.

# References

*  [1]	Berrian, A. (2014, August 22). Project on Music/Voice Separation. Retrieved November 14, 2017, from Project on Music/Voice Separation, UCDavis Mathematics: https://www.math.ucdavis.edu/~aberrian/research/voice_separation/index.html#ref1
*  [2]	Burute, H., & Mane, P. (2015, November). Separation of Singing Voice from Music Background. International Journal of Computer Applications, Vol.129(no. 4), 22 - 26 . Retrieved November 14, 2017, from http://www.ijcaonline.org/research/volume129/number4/burute-2015-ijca-906806.pdf
*  [3]	Candés, E. J., Li, X., Ma, Y., & Wright, J. (2009). Robust Principal Component Analysis? Stanford University. Beijing: Microsoft Research Asia. November 6, 2017 tarihinde https://arxiv.org/pdf/0912.3599.pdf adresinden alındı
*  [4]	Chan, T.-S., & Yang, Y.-H. (2017, February). Informed Group-Sparse Representation for Singing Voice Separation. IEEE Signal Processing Letters, Volume. 24(Issue. 2), 156- 160. doi:10.1109/LSP.2017.2647810
*  [5]	Dave, N. (2013). Feature Extraction Methods LPC, PLP and MFCC In Speech Recognition. International Journal For Advance Research in Engineering And Technology, Volume 1, Issue VI. November 6, 2017 tarihinde alındı
*  [6]	Huang, P.-S., Chen, S. D., Smaragdis, P., & Hasegawa-Johnson, M. (2012). SINGING-VOICE SEPARATION FROM MONAURAL RECORDINGS USING ROBUST PRINCIPAL COMPONENT ANALYSIS. University of Illinois, Electrical and Computer Engineering. Urbana: IEEE. doi:10.1109/ICASSP.2012.6287816
*  [7]	Janse, P. V., Magre, S. B., Kurzekar, P. K., & Deshmukh, R. R. (2014, January). A Comparative Study between MFCC and DWT Feature Extraction Technique. International Journal of Engineering Research & Technology (IJERT), Vol. 3(Issue 1), 3124 - 3127. Retrieved November 1, 2017, from http://www.ijert.org/download/7812/a-comparative-study-between-mfcc-and-dwt-feature-extraction-technique
*  [8]	Kajarekar, S., Malayath, N., & Hermansky, H. (1999). Analysis of Sources of Variability in Speech. 6th European Conference on Speech Communication and Technology (EUROSPEECH’99) (s. 1 - 4). Budapest: ISCA. November 2, 2017 tarihinde https://pdfs.semanticscholar.org/94bb/f27f569f0fa860d26cc871da638a90ae7983.pdf adresinden alındı
*  [9]	Macquarie University. (tarih yok). Chapter 9. Feature Extraction for ASR. November 6, 2017 tarihinde Chapter 9. Feature Extraction for ASR Part II. Speech Recognition: http://web.science.mq.edu.au/~cassidy/comp449/html/ch09.html adresinden alındı
*  [10]	Narang, S., & Gupta, M. (2015, March). Speech Feature Extraction Techniques: A Review. A Monthly Journal of Computer Science and Information Technology, Vol. 4(Issue. 3), 107 - 114. November 1, 2017 tarihinde http://www.ijcsmc.com/docs/papers/March2015/V4I3201545.pdf adresinden alındı
*  [11]	Öcal, K. (2005). Otomatik Konuşma Tanıma Algoritmalarının Uygulamaları. Ankara Universitesi, Fen Bilimleri Enstitüsü Elektronik Mühendisliği Anabilim Dalı. Ankara: Ankara Universitesi. doi:10.1501/0001582
*  [12]	Practical Cryptography. (2013, December 13). Micellaneous: Machine Learning: Mel Frequency Cepstral Coefficient (MFCC) tutorial. November 3, 2017 tarihinde Practical Cryptography: http://practicalcryptography.com/miscellaneous/machine-learning/guide-mel-frequency-cepstral-coefficients-mfccs/ adresinden alındı
*  [13]	Rafii, Z., & Pardo, B. (2013, January). REpeating Pattern Extraction Technique (REPET): A Simple Method for Music/Voice Seperation. IEEE TRANSACTIONS ON AUDIO, SPEECH, AND LANGUAGE PROCESSING, Vol. 21(No. 1), 71 - 81. doi:10.1109/TASL.2012.2213249
*  [14]	Shi, Z. (tarih yok). Singer Traits Identification using Deep Neural Network. Stanford University , Center for Computer Research in Music and Acoustics. Stanford, CA: Stanford University . November 13, 2017 tarihinde https://cs224d.stanford.edu/reports/SkiZhengshan.pdf adresinden alındı
*  [15]	Wang, L., Quian, Y., Scott, M. R., Chen, G., & Soong, F. K. (2012). Computer-Assisted Audiovisual Language Learning. Microsof Research Asia. IEEE Computer Society. November 1, 2017 tarihinde https://pdfs.semanticscholar.org/c031/021ff0f66cb6d5813d6bad216a56472ec7d3.pdf adresinden alındı
*  [16]	Yang, Y.-H. (2013). Low-Rank Representation of Both Singing Voice and Music Accompaniment via Learned Dictionaries. Research Center for IT Innovation. Taiwan: Academia Sinica. Retrieved November 14, 2017, from http://www.ppgia.pucpr.br/ismir2013/wp-content/uploads/2013/09/17_Paper.pdf
*  [17] Schenker, Heinrich, Music Theorist, Wiśniowczyk, 19 June 1868 - Vienna, 4 January 1935.


