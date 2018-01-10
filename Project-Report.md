<p>
    ÇANKAYA UNIVERSITY FACULTY OF ENGINEERING COMPUTER ENGINEERING DEPARTMENT
    Project Report Version 1 CENG 407 Innovative System Design and Development
    I Development of a Karaoke Application for Language Learning Ege Naz
    Alarslan 201311002 Mehmet Ali Bekereci 201311009 Tolga Karaman 201111029
    Advisor: Assist. Prof Dr. A.Nurdan Saran ii Table of Contents
    Abstract..................................................................................................................................................
    iv
    Özet:.......................................................................................................................................................
    iv 1.
    Introduction.....................................................................................................................................1
    1.1 Motivation
    .................................................................................................................................1
    1.2 Problem Statement
    ...................................................................................................................1
    1.3 Solution
    Statement....................................................................................................................2
    2. Literature Search
    .............................................................................................................................3
    2.1
    Introduction...............................................................................................................................3
    2.1.1 Computer Assisted Language Learning
    ..............................................................................................
    3 2.1.2 Karaoke for Computer Assisted Language Learning
    ..........................................................................
    3 2.1.3 The Difficulties of Computer Assisted Language Learning
    ............................................................... 4 2.1.4 Our
    Aim for Karaoke Project
    ..............................................................................................................
    4 2.2 Related
    Work.............................................................................................................................5
    2.2.1 Background Subtraction
    Methods.......................................................................................................
    5 2.2.2 Feature Extraction Methods
    ................................................................................................................
    8 2.2.3 CMU Sphinx Speech Recognition Engine
    API.................................................................................
    11 2.3 Conclusion
    ...............................................................................................................................12
    2.4
    References...............................................................................................................................12
    3. Software Requirements Specification
    ...........................................................................................15
    3.1
    Introduction.............................................................................................................................15
    3.1.1 Purpose
    ..............................................................................................................................................
    15 3.1.2 Scope of
    Project.................................................................................................................................
    15 3.1.3
    Glossary.............................................................................................................................................
    16 3.1.4 References
    .........................................................................................................................................
    17 3.1.5 Overview of Document
    .....................................................................................................................
    17 3.2 Overall Description
    ..................................................................................................................18
    3.2.1 Product Perspective
    ...........................................................................................................................
    18 3.2.2 Development
    Methodology...............................................................................................................
    18 3.2.3 User
    Characteristics...........................................................................................................................
    18 3.3 Requirements
    Specification.....................................................................................................19
    3.3.1 External Interface
    Requirements.......................................................................................................
    19 3.3.2 Functional
    Requirements...................................................................................................................
    19 3.3.3 Performance Requirements
    ...............................................................................................................
    23 3.3.4 Software system
    attributes.................................................................................................................
    24 3.3.5 Safety
    Requirements..........................................................................................................................
    25 4. Software Design Description
    .........................................................................................................25
    4.1
    Introduction.............................................................................................................................25
    4.1.1 Purpose
    ..............................................................................................................................................
    25 4.1.2 Scope
    .................................................................................................................................................
    26 Page iii 4.1.3
    Glossary.............................................................................................................................................
    27 4.1.4 References
    .........................................................................................................................................
    28 4.2 Design
    Overview......................................................................................................................28
    4.2.1 Software Development Methodology Used
    ......................................................................................
    28 4.2.2 Technology
    Used...............................................................................................................................
    28 4.3 Architecture design
    .................................................................................................................29
    4.3.1 Karaoke System Design
    ....................................................................................................................
    29 4.3.2 Architecture Design of
    Karaoke........................................................................................................
    30 4.3.3 Activity
    Diagram...............................................................................................................................
    36 4.3.4 Database Diagram
    .............................................................................................................................
    37 4.3.5 User
    Interfaces...................................................................................................................................
    37 5.
    Conclusions....................................................................................................................................40
    Acknowledgement
    ................................................................................................................................40
    References
    ............................................................................................................................................40
    Page iv Abstract Karaoke is an application that is used for entertainment
    in nowadays. In the karaoke, although scoring seems based on the rate of
    singing song correctly, scoring is calculated according to whether the
    sound signals such as peaks and pit areas in the spectrum, match or not in
    the coding part. In the Karaoke which is our senior project, is an
    application that based on the correct pronunciation of the words during
    singing and score is designated according to these words and matching
    signals, different from other karaoke applications. Aim of this karaoke
    application is teaching English to the children who are pre-kindergarten
    level or elementary school level. Key words: Karaoke, Language Learning
    with using Karaoke, Correct Pronunciation Özet: Karaoke, günümüzde eğlence
    için kullanılan bir uygulamadır. Karaoke'de puanlama, şarkıyı doğru bir
    şekilde söyleme oranına dayanıyor gibi görünse de kodlama kısmında ses
    sinyallerinin eşleşip eşleşmemesine göre hesaplanır. Bitirme projemiz olan
    Karaoke'de, diğer karaoke uygulamalarından farklı olarak şarkının
    sözlerinin doğru söylenmesini baz alan ve buna ek olarak herhangi bir
    karaoke uygulamasında da olduğu gibi ses sinyallerine de bakan ve
    puanlamayı her ikisini de baz alarak hesaplayan bir ürün çıkarmayı
    amaçlıyoruz. Bu uygulama anaokulu ve ilkokul seviyesindeki çocuklara uygun
    olarak dil öğretmek için geliştirilecektir. Anahtar Kelimeler: Karaoke,
    Karaoke Kullanarak Dil öğrenimi, Doğru Telaffuz Page 1 1. Introduction 1.1
    Motivation Motivation in the karaoke project which is our senior project
    can be explained as follow: 1. Every child learns their own language via
    hearing and imitates what they hear. Because of that reason, learning
    foreign language education is not effective enough because it is based on
    reading, writing and grammar. Aim of this project provide to learn English
    to children who are kindergarten level and elementary school level with
    using karaoke education tool application that is based on the natural
    language learning process. 2. Karaoke applications, although scoring seems
    based on the rate of singing song correctly, scoring is calculated
    according to whether the sound signals such as peaks and pit areas in the
    spectrum, match or not in the coding part. Aim of this project is an
    application that based on the correct pronunciation of the words during
    singing and score is designated according to these words and matching
    signals, different from other karaoke applications. 1.2 Problem Statement
    Language is acquired spontaneously by natural ability existing in people.
    Every child learns their own language via hearing and imitates what they
    hear. In other words, there is no conscious and systematic
    learning-teaching situation. This project provide to learn English to
    children who are kindergarten level and elementary school level with using
    karaoke education tool application that is based on the natural language
    learning process. Children will try to learn English simply via singing the
    song they hear. We must solve the issue during singing song that whether
    has correct pronunciation or not and whether speech signals are matched or
    not, at the same time. In addition, because of application that based on
    the correct pronunciation of the words during singing, score is designated
    according to these words and matching signals, different from other karaoke
    applications. As a consequence of these, we must decide to rate of affect
    for correct pronunciation and signal that is matched. Page 2 1.3 Solution
    Statement In this part, we will explain solutions that problems which have
    mentioned in the problem statement part. We will implement karaoke that
    both perceive correct pronunciations of words and matched signal at the
    same time. Scoring shall depend on both correct pronunciation and matched
    signals. We will use MFCC method for feature extraction, CMU Sphinx API for
    speech recognizing and Java programming language for integration and
    implementation of these API and method in the our karaoke application. Page
    3 2. Literature Search 2.1 Introduction In our today’s world, being able to
    use and learn language effectively is one of great skill that any whom may
    have. In order to gain this skill, how early that person started studying
    and focusing the language is vital importance. Because of our learning and
    understanding natures and habits, the older we get, the longer it takes to
    learn language. In that case, our project aims to teach language to certain
    target audience by using Karaoke application. By using our Karaoke
    software, each child will have the ability to recognize and pronounce words
    in the right way by repeating and listening the songs that appropriate for
    their age provided by our Karaoke software. In this report, we discuss and
    explained methods and functions based on our research results about speech
    recognition steps and process which includes, separation of original
    recorded file to the music or acoustic segment file and voice segment file
    (background subtraction), examine the speech and analyze the voice segment
    file methods (feature extraction) and analysis of final data 2.1.1 Computer
    Assisted Language Learning Computer Assisted Language Learning is a study
    field that aims to promote the educational purpose applications and methods
    for language learning and teaching by using computer and substantial
    interactive elements. Especially, the application and study area of
    Computer Assisted Language Learning based on the word processing, games,
    multimedia CD’s, simulations, tutors as computers, problem solving,
    internet applications and presentation packages. 2.1.2 Karaoke for Computer
    Assisted Language Learning Page 4 Based on the research from Microsoft that
    presented by Wang et al [15], using karaoke in order to help and practice
    the English learners by designing with language learning model is really
    helpful and has satisfying results. They used same concept and format of
    karaoke in their research which aims to displaying sentences on the screen
    as person on that video says sentences audibly in order to show and teach
    to the English learners how to pronounce the words. 2.1.3 The Difficulties
    of Computer Assisted Language Learning Pronunciation of same word or
    sentence will not give same digital signals phonetic identity which is
    theoretical in practice, the speech-sounds produced by human beings do no
    more than approximate to this ideal to a greater or less degree, pitch
    which is perceptual property of sounds, speaker, microphone and
    environment. We can say that there are various sources of information in
    speech signals. Although this issue shows the difficulty of speech
    recognition, there are some techniques to extract a sequence of words from
    the signal. The variabilities in the speech signal can be decomposed with
    using ANOVA (Analysis of Variance) technique. In order to analyze the TIMIT
    database which provides speech data for the acquisition of
    acoustic-phonetic knowledge and for the development and evaluation of
    automatic speech recognition systems, ANOVA is used. The researchers [8]
    mention that: “This study concluded that the inter-phoneme variability is
    only 34.1% of the total variability. The remaining within-phoneme
    variability was attributed to context variability (27.9%), variability due
    to the position of the frame with a phoneme (26.5%), and the speaker
    variability (11.6%).” 2.1.4 Our Aim for Karaoke Project According to the
    learning nature of human, understanding and using the language in daily
    life starts with listening and speaking especially as a younger being which
    is our target audience. That’s why, the positive effect of the practice of
    speaking and listening the foreign language dialogs while the process of
    language learning continuous, is undeniable. Especially Page 5 learning the
    pronunciation of the foreign words is possible if that person listens and
    speaks the language with many practice. In that case, our project aims to
    make the process of language learning for kids easier by using more
    efficient, interactive and fun method which is singing popular English
    songs based on their knowledge of English with an eye-pleasing user
    interface. 2.2 Related Work Research about for our senior project and we
    found CMU Sphinx for speech recognizing. Especially speech recognizing is
    important situation in this project by the reason of in different from
    other karaoke applications. Although, there are many implementations about
    Sphinx in GitHub, these are not exactly the same related with our senior
    project. One of the these project is "A Simple Voice Command Application
    powered by Java and Sphinx4 Speech Recognition Library"[9]. This project is
    based on to perceive of spoken words. In our senior project, we will try to
    use Sphinx for perceive of in singing song word. Apart from these, there
    are many implementations about Karaoke with using Java programming language
    in Github but are not exactly the same related with our senior project. One
    of the these project is karaoke application with using Java programming
    language [11]. This Karaoke based on only matching signals.In the Karaoke
    which is our senior project, is an application that based on the correct
    pronunciation of the words during singing and score is designated according
    to these words and matching signals, different from other karaoke
    applications. We will intend to use Java programming language for
    implementation of this project with combination Sphinx and MFCC method.
    2.2.1 Background Subtraction Methods We will briefly describe the
    background subtraction methods on audio files, advantages and disadvantages
    of those methods and why we should and should not use those methods in
    order to find a solution for our problem. 2.2.1.1 REPET (REpeating Pattern
    Extraction Technique) Repeating Pattern Extraction Technique is simple path
    of background subtraction on the music files within a different
    perspective. The main idea of this technique is using the basic principles
    and rules of the music efficiently and creatively. As Heinrich Schenker
    [17], Page 6 music theorists, explain that for every song, one of the main
    structure in music is repetition and has a vital importance of the quality
    of the music analysis. To make it clear for meaning of repetition in music,
    almost all of the songs had built within one or more repeating structure
    that one of the reasons why music sounds harmonic. From this point of view,
    Zahar Rafii [13], declare this technique in order to find a solution on
    extraction on background from foreground mixture. Application areas for
    this technique can be listed as, active noise removal for karaoke
    applications, music/voice transcription, sound separation, audio
    post-production, and music search engine by voice recognition e.g. Based on
    their experiments for sets of 1000 real-life music file, this approach for
    background subtraction is usable and practicable for our problem. a.
    Advantages and Disadvantages of REPET Advantages of this techniques can be
    listed as follow: • Can be performed and applied very easily and swiftly
    compared to other background subtraction methods and techniques. • From
    beginning to end of the usage of this technique is completely automated.
    Therefore, no user input needed or requested. • Compared to the other
    techniques, REPET does not require any system training. Disadvantages of
    this technique can be listed as follow: • Since REPET’s assumption is being
    presented efficient and fixed repetition pattern in each music file.
    However, repetitions could be also occurred intermittently or without a
    global or local period. In that case, this technique can create separated
    foreground music file within a little background sounds. • This technique
    might not be construct a repeating mask which could be able to extract some
    of the dominant features of background music, such as drum sounds. •
    Isolation of voices from the high-frequency background is failing to
    satisfy the expectations. Page 7 2.2.1.2 SVS-RPCA (Singing-Voice Separation
    from Monaural Recording Using Robust Principle Component Analysis) SVS-RPCA
    implements and algorithm from Candés, Li, Ma and Wright [3] called robust
    principal component analysis. It assumes that the repetitive nature of the
    instrumental elements relegates them to a low-rank sunspace, whereas the
    voice is sparse and has more variation thus Huang et al. implement the
    robust principal component analysis technique of matrix factorization
    algorithm for decomposition into low-rank and sparse matrices. [1] a.
    Advantages and Disadvantages of SVS-RPCA Advantages of this method can be
    listed as follow: • In order to understand, performed and future adding,
    training data does not need. • Easy to understand. • This algorithm is
    actually blind algorithm. Therefore, user input is not requested and give
    an opportunity to automatic processing. Limitation of this method can be
    listed as follow: • Even though this algorithm is blind algorithm, setting
    and deciding experience and test sets are important in order to get the
    correct output. • Hard to re-implement or develop in future process.
    2.2.1.3 MLRR (Multiple Low-Rank Representation) One of the biggest problem
    of the separation background noise is condition of the final version of the
    separated segments. The reason why it occurs while performing background
    subtraction is each song might include low-rank also. The main idea of this
    method is based on the layers of the music which listed as human vocal,
    melody line, bass line and percussion. Page 8 Based on this inspection,
    Yi-Hsuan Yang [16], introduce the technique of understanding the outline of
    subspaces and then processing the data. In order to clarify the
    representation, he propose the idea of learning subspace structures of
    human voices and instrumental sounds from an assemblage of clean signals
    and then based on the learned subspaces, calculating low-rank
    representation for human voice and instrumental sounds that any song
    includes by using MLRR (Multiple Low-Rank Representation) and online
    dictionary learning in order to learning the subspaces, also. a. Advantages
    and Disadvantages of MLRR Advantages of this algorithm can be listed as
    follow: • In order to increase the percentage of the separation quality,
    more coaching data can be accumulating. • Understanding, analyzing and
    recognizing simultaneously sparse for both vocal sounds and instrumental
    sounds is much more easier and ends with leading less errors. • This method
    also provides way more structures compared to the other methods.
    Disadvantages of this algorithm can be listed as follow: • For each song
    might include undesired noticeable fragment. The reason why this problem
    occurs is each separated sound actually a linear consolidation of the
    structures in the pre-learned dictionaries. • It requires more computation
    time and applicable online dictionary algorithm. • Choosing the dictionary
    has vital importance to describing the quality of the separation. If this
    part would not have done correctly and wisely, it may occur some problems
    such as creating instrumental part that sounds different compared to the
    original one. 2.2.2 Feature Extraction Methods There are many algorithms in
    literature related to feature extraction such as LPC (Linear Predictive
    Coding), Mel Frequency Cepstral Coefficients (MFCC), and Perceptual Linear
    Prediction (PLP). Most of these methods convert speech signals into
    perceptually meaningful parameter vectors. In this part of our report, we
    will briefly describe the feature Page 9 extraction algorithms that
    applicable for our project and the pros and cons of those algorithms based
    on the final results. 2.2.2.1 LPC (Linear Predictive Coding) LPC analysis
    is one of the most popular methods for obtaining spectral information from
    a speech signal and one of the coding-compression methods. The LPCC (Linear
    Predictive Cepstral Coefficient) method is based on transforming LPC
    coefficients into cepstral coefficients with Fourier transform. Therefore,
    in this method, firstly LPC coefficients have to obtained and then continue
    to perform other operations. Although there are three basic ways for
    solving LPC equation which is complicated such as Lattice Method,
    Covariance Method and Autocorrelation Method, Autocorrelation Method is
    commonly used. a. Advantages and Disadvantages of LPC LPC is widely used in
    speech recognition. However, LPC have some disadvantages and it reduce
    speech recognition system performance in practice. Cause of the
    underperformance of LPC, although LPC can finely-modelled the peaks in the
    spectrum, the pit areas in the spectrum can’t finely-modelled. In addition,
    there are some differences between speakers for speech in LP parameters.
    This issue show that underperformance of LPC in speech recognition system
    independent from speakers. 2.2.2.2 PLP (Perceptually Based Linear
    Predictive Analysis) It is a variation of LPC and was firstly discovered by
    Hermansky [8] in 1990. In the PLP, a number of parameters are calculated
    like in LPC. PLP parameters are calculated by combining the DFT (Discrete
    Fourier Transform) and LP (Linear Estimation) techniques. Page 10 2.2.2.3
    MFCC (Mel Frequency Cepstral Coefficient) Process of voice recognition
    technology to accurately and quickly in the digital environment is quite
    difficult and important. The concept of sound is infinite knowledge.
    Analyzing and synthesizing a complex audio signal cannot be done directly.
    For this reason, digital signal processing such as Feature Extraction and
    Feature Matching has been developed. Several methods, including Linear
    Predictive Coding (LPC), have been evaluated to describe a straightforward
    and forward method for an audible signal. MFCC is one of the most used
    feature extraction methods in speech recognition field. Attribute
    extraction is used both in the enrollment and detection phase. The purpose
    of extracting attributes is to summarize the amount of data, but without
    compromising the acoustical characteristics that define the speaker. A
    linguistic message contains all the information about the property to
    extract the vector MFCC, human speech production and speech perception of
    parts of it. The severity of the human hearing system sounds MFCC and
    screen mimics the logarithmic perception and basic frequency and
    characteristics of their harmonic exclusions dependent on speaker tries to
    eliminate. The dynamic nature of the speech to represent, MFCC, feature
    vector of change over time as part of the property also includes the. Mel
    Frequency Cepstral Coefficient (MFCC), is the most successful property is
    used in the field of Speech Processing. Speech is a non-constant signal.
    Therefore, normal signal processing techniques cannot be applied directly
    People working on this area discovered that if the speech signal is
    observed using a very small duration window, the speech content in that
    small duration appears to be more or less stationary. This brought the
    concept of the processing as soon as possible. In this technique, a
    small-time window for processing at a time (for example 25 mil seconds) can
    be considered. This is called a small-time frame. To process window, shift
    all the talk portion called equal steps, you must continuously move from
    the beginning to the end of the segment. Determined the code that you have
    the frame size and frame based on spatial value, gives you M frame. Page 11
    a. Advantages and Disadvantages of Mel-Frequency Cepstrum Characteristics:
    Used for speech processing tasks. Mimics the human auditory system. Mel
    frequency scale: linear frequency spacing below 1000Hz &amp; a log spacing
    above 1000Hz. Advantages: The recognition accuracy is high. That means the
    performance rate of MFCC is high. MFCC captures main characteristics of
    phones in speech. [10] Low Complexity. Located in logarithmic frequency
    bands as the human system unless MFCC reaction from other systems closer.
    [7] Disadvantages: In background noise MFCC does not give accurate results.
    The filter bandwidth is not an independent design parameter. [10]
    Performance might be affected by the number of filters. MFCC values are not
    very robust in the presence of noise, Splicers, and therefore, to reduce
    the effect of noise speech recognition systems it is common to normalize
    the values. [7] 2.2.3 CMU Sphinx Speech Recognition Engine API Originally
    designed at Carnegie Mellon University, Sphinx is a speech recognition
    engine that uses LPC derivatives with discrete Hidden Markov Models and is
    entirely designed in the Java programming language. Since the release of
    version 1.1, Sphinx supports real-time indexes. Since then, it has
    continued to make it more stable and robust. The reason why many people
    want to use this library is that the concepts like "no indexing, crontasks,
    main + delta schemes, and so on are easy to understand. A simple rule to
    choose sphinx4 is the following: • If you need flexibility and managability
    ⇢ use sphinx4 There must be a diarization framework, an adaptation
    framework, and the postprocessing framework, and all of them must be in a
    business unit for a large word decoder. The flexibility of sphinx4 allows
    you to construct such a system rapidly. Page 12 We have not found a Karaoke
    application previously made with Sphinx4. In similar applications, the
    Voice Command application is a work created by Java and Sphinx4 libraries
    [9]. This project describes how to send a voice command to a computer.
    Unlike Spinx4 used a web based project management catalog and event
    subscription system [10]. To collect the data it operates on, Sphinx will
    interface with external project management system APIs acquire project
    metadata and event information. 2.3 Conclusion In the literature review for
    our senior project that is “Development of a Karaoke Application for
    Language Learning”, we found two basis methods for analysis such as
    background subtraction and feature extraction. We choose REPET method for
    background subtraction because of that applying of this method is easy and
    the success rate is high. Also, MFCC is appropriate method for feature
    extraction. Because of the accuracy in speech recognition is high, the
    performance of this method is high. 2.4 References [1] Berrian, A. (2014,
    August 22). Project on Music/Voice Separation. Retrieved November 14, 2017,
    from Project on Music/Voice Separation, UCDavis Mathematics:
    https://www.math.ucdavis.edu/~aberrian/research/voice_separation/index.html#ref1
    [2] Burute, H., &amp; Mane, P. (2015, November). Separation of Singing
    Voice from Music Background. International Journal of Computer
    Applications, Vol.129(no. 4), 22 - 26 . Retrieved November 14, 2017, from
    http://www.ijcaonline.org/research/volume129/number4/burute-2015-ijca-906806.pdf
    [3] Candés, E. J., Li, X., Ma, Y., &amp; Wright, J. (2009). Robust
    Principal Component Analysis? Stanford University. Beijing: Microsoft
    Research Asia. November 6, 2017 tarihinde
    https://arxiv.org/pdf/0912.3599.pdf adresinden alındı [4] Chan, T.-S.,
    &amp; Yang, Y.-H. (2017, February). Informed Group-Sparse Representation
    for Singing Voice Separation. IEEE Signal Processing Letters, Volume.
    24(Issue. 2), 156- 160. doi:10.1109/LSP.2017.2647810 [5] Dave, N. (2013).
    Feature Extraction Methods LPC, PLP and MFCC In Speech Recognition.
    International Journal For Advance Research in Engineering And Technology,
    Volume 1, Issue VI. November 6, 2017 tarihinde alındı [6] Huang, P.-S.,
    Chen, S. D., Smaragdis, P., &amp; Hasegawa-Johnson, M. (2012). SINGINGVOICE
    SEPARATION FROM MONAURAL RECORDINGS USING ROBUST Page 13 PRINCIPAL
    COMPONENT ANALYSIS. University of Illinois, Electrical and Computer
    Engineering. Urbana: IEEE. doi:10.1109/ICASSP.2012.6287816 [7] Janse, P.
    V., Magre, S. B., Kurzekar, P. K., &amp; Deshmukh, R. R. (2014, January). A
    Comparative Study between MFCC and DWT Feature Extraction Technique.
    International Journal of Engineering Research &amp; Technology (IJERT),
    Vol. 3(Issue 1), 3124 - 3127. Retrieved November 1, 2017, from
    http://www.ijert.org/download/7812/a-comparative-studybetween-mfcc-and-dwt-feature-extraction-technique
    [8] Kajarekar, S., Malayath, N., &amp; Hermansky, H. (1999). Analysis of
    Sources of Variability in Speech. 6th European Conference on Speech
    Communication and Technology (EUROSPEECH’99) (s. 1 - 4). Budapest: ISCA.
    November 2, 2017 tarihinde
    https://pdfs.semanticscholar.org/94bb/f27f569f0fa860d26cc871da638a90ae7983.pdf
    adresinden alındı [9] Macquarie University. (tarih yok). Chapter 9. Feature
    Extraction for ASR. November 6, 2017 tarihinde Chapter 9. Feature
    Extraction for ASR Part II. Speech Recognition:
    http://web.science.mq.edu.au/~cassidy/comp449/html/ch09.html adresinden
    alındı [10] Narang, S., &amp; Gupta, M. (2015, March). Speech Feature
    Extraction Techniques: A Review. A Monthly Journal of Computer Science and
    Information Technology, Vol. 4(Issue. 3), 107 - 114. November 1, 2017
    tarihinde http://www.ijcsmc.com/docs/papers/March2015/V4I3201545.pdf
    adresinden alındı [11] Öcal, K. (2005). Otomatik Konuşma Tanıma
    Algoritmalarının Uygulamaları. Ankara Universitesi, Fen Bilimleri Enstitüsü
    Elektronik Mühendisliği Anabilim Dalı. Ankara: Ankara Universitesi.
    doi:10.1501/0001582 [12] Practical Cryptography. (2013, December 13).
    Micellaneous: Machine Learning: Mel Frequency Cepstral Coefficient (MFCC)
    tutorial. November 3, 2017 tarihinde Practical Cryptography:
    http://practicalcryptography.com/miscellaneous/machine-learning/guide-melfrequency-cepstral-coefficients-mfccs/
    adresinden alındı [13] Rafii, Z., &amp; Pardo, B. (2013, January).
    REpeating Pattern Extraction Technique (REPET): A Simple Method for
    Music/Voice Seperation. IEEE TRANSACTIONS ON AUDIO, SPEECH, AND LANGUAGE
    PROCESSING, Vol. 21(No. 1), 71 - 81. doi:10.1109/TASL.2012.2213249 [14]
    Shi, Z. (tarih yok). Singer Traits Identification using Deep Neural
    Network. Stanford University , Center for Computer Research in Music and
    Acoustics. Stanford, CA: Stanford University . November 13, 2017 tarihinde
    https://cs224d.stanford.edu/reports/SkiZhengshan.pdf adresinden alındı [15]
    Wang, L., Quian, Y., Scott, M. R., Chen, G., &amp; Soong, F. K. (2012).
    Computer-Assisted Audiovisual Language Learning. Microsof Research Asia.
    IEEE Computer Society. November 1, 2017 tarihinde
    https://pdfs.semanticscholar.org/c031/021ff0f66cb6d5813d6bad216a56472ec7d3.pdf
    adresinden alındı Page 14 [16] Yang, Y.-H. (2013). Low-Rank Representation
    of Both Singing Voice and Music Accompaniment via Learned Dictionaries.
    Research Center for IT Innovation. Taiwan: Academia Sinica. Retrieved
    November 14, 2017, from
    http://www.ppgia.pucpr.br/ismir2013/wp-content/uploads/2013/09/17_Paper.pdf
    [17] Schenker, Heinrich, Music Theorist, Wiśniowczyk, 19 June 1868- Vienna,
    4 January 1935. Page 15 3. Software Requirements Specification 3.1
    Introduction 3.1.1 Purpose The purpose of this document is explaining that
    “Development of a Karaoke Application for Language Learning” which is our
    senior project. Aim of this project is teaching English to the children who
    are pre-kindergarten level or elementary school level. This SRS document
    consists of detail information about requirements like as hardware and
    software requirements and describes target audience and its user interface
    of our senior project. Also, the SRS document explains how user types and
    administrator can interact with the application or system. 3.1.2 Scope of
    Project Language is acquired spontaneously by natural ability existing in
    people. Every child learns their own language via hearing and imitates what
    they hear. In other words, there is no conscious and systematic
    learning-teaching situation. Because of that reason, learning foreign
    language education is not effective enough because it is based on reading,
    writing and grammar. Aim of "Development of a Karaoke Application for
    Language Learning” which is our senior project is providing to learn
    English to children who are kindergarten level and elementary school level
    with using karaoke education tool application that is based on the natural
    language learning process. Children will try to learn English simply via
    singing the song they hear. In the project, there are three actors who are
    administrator, teacher and family user. Administrator has the authority on
    the system and user types. Administrator add song and their lyrics to
    system and users can sing existing songs. Also, administrator give user
    account to users according to their types. Both teacher and user basically
    reach same operations in the application such as singing song, viewing
    score table. However, they reach to the application interface in the same
    way that they are authorized. Page 16 3.1.3 Glossary Term Definition
    Background Subtraction Background subtraction is a technique in the fields
    of image processing and computer vision [7]. Feature Extraction Feature
    extraction is a term used with computers and machine learning [1].
    Stakeholders Any person who has contribution in the project. Karaoke Form
    of entertainment in which a machine plays the tunes of songs, and people
    take it in turns to sing the words [2]. Scrum Management and control
    process that cuts though complexity to focus on building products that
    meets business needs [4]. Sprint Regular, repeatable work cycle in scrum
    methodology during which work is completed and made ready for review [5].
    Functional Requirement Requirement Document defines the functionality of a
    system or one of its subsystems [6]. Non-Functional Requirement
    Non-functional requirements are any other requirement than functional
    requirements. These are the requirement that specifies criteria that can be
    used to judge the operation of a system, rather than specific behaviors
    [3]. Page 17 3.1.4 References • [1] Alleydog. (tarih yok). Alleydog.
    December 8, 2017 tarihinde Alleydog.com's online glossary:
    https://www.alleydog.com/glossary/definition.php?term=Feature+Extraction
    adresinden alındı • [2] HarperCollins Publishers. (tarih yok). Collins
    English Dictionary. December 1, 2017 tarihinde Karaoke Definition and
    Meaning | Collins English Dictionary:
    https://www.collinsdictionary.com/dictionary/english/karaoke adresinden
    alındı • [3] LBushkin. (2013, May 10). Stack Overflow. December 1, 2017
    tarihinde What is functional and non-functional requirements? - Stack
    Overflow:
    https://stackoverflow.com/questions/16475979/what-is-functional-and-nonfunctional-requirement/16476014#16476014
    adresinden alındı • [4] Scrum. (2017, November). Scrum. December 4, 2017
    tarihinde What is Scrum?: https://www.scrum.org/resources/what-is-scrum
    adresinden alındı • [5] Techopedia. (tarih yok). Techopedia. December 5,
    2017 tarihinde What is Scrum Sprint - Definition from Techopedia:
    https://www.techopedia.com/definition/13687/scrum-sprintadresinden alındı •
    [6] TutorialsPoint. (tarih yok). TutorialsPoint. December 1, 2017 tarihinde
    Functional Requirements:
    https://www.tutorialspoint.com/software_testing_dictionary/functional
    _requirements.htmadresinden alındı • [7] Wikipedia. (2017, December 2).
    Background Substraction- Wikipedia. December 9, 2017 tarihinde Wikipedia:
    https://en.wikipedia.org/wiki/Background_subtraction adresinden alındı
    3.1.5 Overview of Document The second part of the document explains the
    purpose of the project and target audience, the development methodology of
    project and requirements of actors. In the Page 18 requirements
    specifications part, functional and non-functional requirements of the
    project is explained. 3.2 Overall Description 3.2.1 Product Perspective
    This project is an application that based on the correct pronunciation of
    the words during singing and score is designated according to these words
    different from other karaoke applications. This application will be
    developed suitably for children who are kindergarten level and elementary
    school level. 3.2.2 Development Methodology We decided to use the scrum,
    which is one of the agile project management methodologies for our project
    because of the success rate of the agile method is higher than the
    waterfall method [1]. Our project based on implementation of feature
    extraction methods, background subtraction methods, speech to text methods
    etc. and all of these steps related with each other. Because of this, main
    work is divided into sprints in scrum methodology and these sprints provide
    to reduce risk and releasing a high quality product. 3.2.3 User
    Characteristics 3.2.3.1 Administrator 1. Administrator must know how to use
    a computer. 2. Administrator must know English because of application is
    based on English. 3.2.3.2 Teacher 1. Teacher must work in a school or
    kindergarten. 2. Teacher must know how to use a computer. 3. Teacher must
    know English because of application is based on English. Page 19 3.2.3.3
    Family User 1. Family user should has kid or kids who are pre-kindergarten
    level or elementary school level. 2. Family user must know how to use a
    computer. 3. Family user must know English because of application is based
    on English. 3.3 Requirements Specification 3.3.1 External Interface
    Requirements 3.3.1.1 User interfaces The user interface will be worked on
    Ubuntu 14.04+ and Debian8+ [3]. 3.3.1.2 Hardware interfaces This software
    requires one microphone, one speaker, a microphone jag and speaker jag.
    Depends on the microphone that user provide, it might requires installing
    necessary drivers in order to use device properly. 3.3.1.3 Software
    interfaces There are no external software interfce requirements. 3.3.1.4
    Communications interfaces There are no external communications interface
    requirements 3.3.2 Functional Requirements 3.3.2.1 Operations of
    Administrator Use Case Use Case: • Login Page 20 • Add Song • Add Lyrics •
    Update Song • Delete Song • Create Teacher/Family User Account • Update
    User • Delete User • Logout Diagram: Figure 1 Operations of Administrator
    Use Case Brief Description: Figure 1 is related to what can administrator
    do in the system and what changes can be made by administrator. Page 21
    Initial Step by Step Description: 1. Administrator shall entry to
    application via using unique name and their password. 1.1. If the user name
    or password is invalid, user will try to login again. 2. Administrator
    shall add songs to the system according to level. Songs shall be three
    levels. At the same time, their lyrics have to add to the system. 3.
    Administrator has the authority to update the song like as changing lyrics,
    rename song name etc. 4. Administrator has the authority to delete song
    from system. 5. Administrator has the authority creating account according
    to types of user. Teacher and family user will have access to the
    application interface that is specific to them and the operations that they
    can do will be determined by these interfaces. 5.1. If user type is family
    user, s/he can add user, delete user, update user and update personal
    information different from teacher. 5.2. If user type is teacher,
    administrator shall create a class rooster for class. Teacher can delete,
    update existing class roster or create a new class via teacher type
    account, different from family user. 6. Administrator has the authority to
    update all user types like as changing username or password. 7.
    Administrator has the authority to delete all user types from system. 8.
    Administrator can exit from the application. 3.3.2.2 Operations of User
    Types Use Case Use Case: • Login • Sing Song • View Score Table • Update
    Personal Information • Add Family User • Update Family User • Delete Family
    User • Add Class Roster Page 22 • Update Class Roster • Delete Class Roster
    • Logout Diagram: Figure 2 Operations of User Types Use Case Brief
    Description: Figure 2 is related to the operations that user types what can
    do in application according to own type. Both teacher and user basically do
    same operations in the application Page 23 such as singing song, viewing
    score table. However, they reach to the application interface in the same
    way that they are authorized. Initial Step by Step Description: 1. Teacher
    and family user shall entry to application via using unique name and their
    password. 1.1. If the user name or password is invalid, user will try to
    login again. 2. Both of teacher and family user shall sing a song that is
    uploaded by the administrator to system and the rate of singing correctly
    will be shown as a score. 2.1. The next level will be available after
    passing previous level. 3. Both of teacher and family user can view score
    table of user for songs that sing beforehand. 4. Family user can update
    personal information such as changing username and password. 5. Family user
    can add user to application interface that own access. 6. Family user can
    delete user from the application interface that own access. 7. Family user
    can update existing user in the application interface that own access. 8.
    Teacher can add new class roster to the application interface that own
    access. 9. Teacher can delete existing class roster in the application
    interface that own access. 10. Teacher can update existing class like as
    adding, deleting and updating user in the application interface that own
    access. 11. Both user types can exit from the application. 3.3.3
    Performance Requirements Displaying lyrics on the screen with the song
    simultaneously is mandatory. Also, total period of processing the recorded
    song, calculating and displaying the score table may change based on users
    and hardware that affects to the software based on how rapidly it runs.
    Minimal requirements for processing the songs are listed as below [2]. 1.
    Minimum 25GB storage 2. Any PC that supports OpenGL version 3.0 or higher
    Page 24 3. Ubuntu 14.04 (with kernel version 3.19 or higher), Ubuntu 15.10,
    Ubuntu 16.04, Debian 8, Debian 9 that must be 64-bit OS. 4. Minimum 2GHz
    dual core processor 5. Minimum 2GB RAM 6. A speaker and microphone jag on
    PC 3.3.4 Software system attributes 3.3.4.1 Portability Karaoke Application
    for Language Learning will be developed with using combinations of Java,
    MATLAB and Sphinx. This project can be used in all operating systems that
    are Mac OS, Windows and Ubuntu. However, the Sphinx provides a guarantee
    for the Ubuntu operating system. Although, it works on Windows and Mac OS,
    guarantee is not provided. 3.3.4.2 Performance The calculation of the
    success rate should within 1 to 3 minutes. 3.3.4.3 Usability • There are
    three levels for songs. • Each song takes about 2 minutes. • When user
    finish singing song, their score and whether the user has passed the level
    should be displayed. 3.3.4.4 Adaptability This project can be used in all
    operating systems that are Mac OS, Windows and Ubuntu. 3.3.4.5 Scalability
    There is no scalability because of only one of the user types use
    application at a time. Page 25 3.3.5 Safety Requirements There should not
    be anything between the monitor and child. Otherwise, the child who is
    student in elementary school will not be able to see the lyrics. On the
    other hand, the fact that the monitor is close to the child can cause eye
    disorder. The environment should be quiet for the microphone should
    properly perceive the sound. If child listens the song from loud voice
    headphones, the loudness of the headphones can be harmful to the ear of the
    child and can cause yelling when singing. 4. Software Design Description
    4.1 Introduction 4.1.1 Purpose This software design document describes the
    architecture and system design of project titled as “Development of a
    Karaoke Application for Language Learning”. The target audience of the
    project is children who are pre-kindergarten level or elementary school
    level in nursery schools. This application will provide an opportunity to
    learning English language with more educational yet fun way by using key
    elements of Karaoke game for children. Our aim for this project is creating
    a joyful and educational environment that will help children for
    understanding and learning English language and teach them how to pronounce
    English words. The purpose of “Development of a Karaoke Application for
    Language Learning” project is to design “Karaoke for Kids” application that
    includes many songs, lyrics and score table for both schools and families
    who willing to provide children an opportunity to learn and understand
    English language with the proper level for their age. This application
    consists of three main parts which are displaying animations and lyrics to
    the screen, recording user’s voice and operate with that sound, displaying
    the score table. In the part of displaying animations and lyrics to the
    screen in the application, user will select a song in the playlist that
    they’ve chosen and managed. After that, application will open karaoke panel
    for user to Page 26 see the lyrics with appealing animation that display
    simultaneously with the song and listening the song. In the recording
    user’s voice and operate with that sound part of the application, user will
    sing the song that she/he had chosen earlier, by using microphone
    simultaneously with the screen that shows lyrics of the song and
    application will record user’s voice and start examining that sound. The
    way of examining of the sound is includes some steps which are background
    subtraction of the sound, recognizing the speech in the sound by using
    frequency of the sound for the specific period time with real-time speech
    recognition, translating the speech into text and store that text. After
    the examination of the sound, application will calculate the success rate
    of similarity between original song and user’s voice and send the details
    of success to the score table. User can only sing one song at a time and
    can see the score table after the examining process is done. In the part of
    displaying the score table in the application, user can see the details of
    success rate which consist of percentage of similarity and number of words
    that match with the original song, which song that user sing, which user
    sing a song, and date. Our application is designed to be used with screen,
    microphone, speaker, keyboard and mouse. In order to increase the rate of
    reliability, high quality microphones may use but regardless the type of
    microphone application will run anyways. In order to supply a better
    inclusion, this SDD consist of various diagrams such as UML diagram of the
    project, activity diagram and block diagram. 4.1.2 Scope This document
    includes a complete explanation of the design of “Development of a Karaoke
    Application for Language Learning”. The aim of our project is building a
    platform that provides language learning for kids within in a fun
    enviroment by using Karaoke application, so they can still have fun while
    learning English language. In order to calculate score for each song, we
    deem suitable to compare original lyric with text that created from
    recorded sound in realtime. For this purpose, we decide to use Sphinx4
    libraries for approaching the real-time solution for our goal. Despite the
    fach that Sphinx libraries can recognize the speech, it cannot specify some
    data for displaying the specific values for specific period of time that
    includes frequency, time of starting the sound or song etc. Therefore, in
    order to handle the sound process period Page 27 successfully and calculate
    and use valid data for specific time, we decided to use Java Speech
    libraries with Sphinx libraries. 4.1.3 Glossary Term Definition Speech
    Recognition Capability of an electronic device to understand spoken words.
    Speech Engine Software that gives your computer the ability to play back
    text in a spoken voice. [4] Hidden Markov Model Statistical Markov model in
    which the system being modeled is assumed to be a Markov process with
    unobserved (i.e. hidden) states. [3] LPC Tool used mostly in audio signal
    processing and speech processing for representing the spectral envelope of
    a digital signal of speech in compressed form, using the information of a
    linear predictive model. [1] Open-Source Software Software that its source
    code available with license which provides to use for study, change and
    distribute in which copyright holder provides. Sun Microsystems, Inc Former
    American manufacturer of computer workstations, servers, and software. In
    2010 the company was purchased by Oracle Corporation, a leading provider of
    database management systems. [2] SDD Software Design Document Family Users
    Participants in the family and home environment. Page 28 4.1.4 References •
    [1] Deng, L., &amp; O'Shaughnessy, D. (2003). 2.2 Analysis Based on Linear
    Predictive Coding. Marcel Dekker CRC Press. Retrieved December 12, 2017,
    from
    https://books.google.com.tr/books?id=136wRmFT_t8C&amp;hl=tr&amp;source=gbs_navl
    inks_s • [2] Hall, M. (2014, September 20). Sun Microsystems, Inc. |
    American Company | Britannica.com. Retrieved December 13, 2017, from
    Encyclopædia Britannica:
    https://www.britannica.com/topic/Sun-Microsystems-Inc • [3] Jurafsky, D.,
    &amp; Martin, J. H. (2014). Hidden Markov Models. In D. Jurafsky, &amp; J.
    H. Martin, Speech and Language Processing (Vol. Vol 3). London: Pearson.
    Retrieved December 13, 2017, from
    https://web.stanford.edu/~jurafsky/slp3/9.pdf • [4] Microsoft ©. (2017).
    Microsoft © Developer Network. Retrieved December 12, 2017, from Speech
    engines: https://msdn.microsoft.com/en-us/library/gg650238.aspx 4.2 Design
    Overview 4.2.1 Software Development Methodology Used We decided to use the
    scrum, which is one of the agile project management methodologies for our
    project because of the success rate of the agile method is higher than the
    waterfall method [4]. In this project management methodology, main work is
    divided into four sprints that will complete within average 30 days. Our
    project based on implementation of feature extraction methods, background
    subtraction methods, speech to text methods etc. and all of these steps
    related with each other. Because of this, main work is divided into sprints
    in scrum methodology and these sprints provide to reduce risk and releasing
    a highquality product. 4.2.2 Technology Used CMU Sphinx which also called
    as Sphinx, is term of describing a group of opensource speech recognition
    systems and components that includes speech recognizers which is called as
    Sphinx 2-4 and an acoustic model trainer which is called as SphinxTrain
    developed Page 29 at Carnegie Mellon University that supported from Sun
    Microsystems. Sphinx 4 is a speech recognition engine that provides more
    flexible framework that use discrete Hidden Markov Model and LPC-derived
    parameters and designed and build completely in the Java programming
    language. Sphinx developed on an open-source platform, and is available to
    researchers, developers, and commercial organizations freely at any stage
    of development. Main goals for these developments are developing
    configuration management, implementing speaker adaptation, developing a
    brand new acoustic model trainer e.g. Based on the report on Penn State
    University [7] testing results, for small vocabulary, word error rating
    (WER%) for recognizing words is 9.8% [7] which is really reliable result
    compared to other speech engines. That’s why, we decided to use this engine
    in our project. Building and programming part of the application will be
    handled by JavaTM. Java is a high-level object oriented programming
    language and computing platform that can be work and run cross-platform
    from laptops, datacenters, servers, cell phones e.g. released by Sun
    Microsystems in 1995.[6][8] The reasons why we use Java programming
    language are Sphinx 4 is written by completely Java and powerful graphic
    libraries of Java. 4.3 Architecture design 4.3.1 Karaoke System Design Page
    30 Figure 1 Sequence Diagram The components of the Karaoke project are
    shown in Figure 1. All designed systems are shown on the block diagram. The
    system has X subsystems. 4.3.2 Architecture Design of Karaoke 4.3.2.1 Class
    Diagram Page 31 Figure 2 Class Diagram of Karaoke for Teacher Figure 2.
    shows information about connections between the systems within the
    simulation. MasterMain Class is application main system, which includes
    other main components. This class responsible for running and linking main
    components within system. Karaoke Class is responsible for displaying and
    choosing song in the system and deciding which student will sing a song.
    SpeechRec Class is main class for examining the sound and calculating
    success rate. It is responsible for displaying flowing lyric animation,
    recording sound, speech-to-text operation, comparing files between original
    and recorded ones and calculating success rate for that song. ScoreSelect
    Class is responsible for displaying and selecting classes and student into
    a table for teacher. ScoreTable Class is responsible for Page 32 displaying
    score history for specific class or student. Classes Class is main part of
    class roster operation. It is responsible for adding, updating and deleting
    a class. OperationClasses Class is responsible for add new student to any
    classes and also update or delete any student from any classes. Figure 3
    Class Diagram of Karaoke for Family Users Figure 3. shows information about
    connections between the systems within the simulation. MasterMain Class is
    application main system, which includes other main components. This class
    responsible for running and linking main components within system. Karaoke
    Class is responsible for displaying and choosing song in the system and
    deciding which user will sing a song. SpeechRec Class is main class for
    examining the sound and calculating success rate. It is responsible for
    displaying flowing lyric animation, recording sound, speech-to-text
    operation, comparing files between original and recorded ones and
    calculating success rate for that song. ScoreSelect Class is responsible
    for displaying and Page 33 selecting users into a table for family user.
    ScoreTable Class is responsible for displaying score history for specific
    user. UserList Class is responsible for creating, updating or deleting
    another user in the system. 4.3.2.2 Account Management Summary: Account
    management system is used by all types of users and admin. For schools,
    teacher can add, update or delete class roster. For family users, parents
    can update their personal information, add, update or delete family another
    family user. Login and logout are available for both teachers and family
    users. Admin can login, logout, create family user or teacher account,
    update or delete any user in the account management system. Actor: Admin,
    Teacher, Family User Precondition: User must run the application. Basic
    Sequence: 1. Family user and teacher must login to the application by
    entering his/her email or username and password. 2. Family user can update
    their personal information by selecting Update Personal Information link
    from family user’s menu. 3. Teacher can list, add, update or delete class
    roster by selecting “Classes” link in the teacher’s menu. 4. Admin can
    create, update or delete family user or teacher account in the “Accounts”
    link in the admin panel by clicking create, update or delete buttons. 5.
    Any user can exit from the system by clicking “Logout” button on the menu.
    Exception: Application may not find any connection to the database. Post
    Condition: None Priority: Low Page 34 4.3.2.3 Karaoke Panel Summary: This
    system is used by all types of users includes admin. Admin can add, delete
    or update song to the system with manipulating the lyrics also. Family user
    and teacher can select a song in the playlist that consist of the songs in
    the system and start playing the song. After that, system will calculate
    the success rate based on the similarity between recorded file and original
    file. Actor: Admin, Teacher, Family User Precondition: Users must login to
    the system. For admin, adding song with lyric is a must. For family user
    and teacher, selecting a song and selecting Karaoke Panel in the menu is a
    must. Family user must choose which user will sing a song, and teacher must
    choose which class and which student will sing a song before playing a
    song. Basic Sequence: 1. Admin can add, delete or update song to the system
    with manipulating the lyrics also by selecting “Songs” link in the admin
    menu by clicking add, delete or update song. 2. Family user can select an
    any user by selecting “Select Player” button in the Karaoke Panel. 3.
    Teacher can select a class and select a student by selecting “Select Class”
    and “Select Student” buttons in the Karaoke Panel. 4. Family user and
    teacher can select a song in the playlist that consist of the songs in the
    system and by clicking “Sing” button in the panel, they can start playing
    the song. 5. Family user and teacher can sing a song by using microphone
    simultaneously with the original song that hearable from speaker. 6. Family
    user and teacher can see the lyrics on the screen by the flowing animation
    simultaneously with original song that hearable from speaker. Exception:
    Microphone can be failed or may not be connected to the computer properly.
    Application may not find any connection to the database that consist of
    songs. Post Condition: Success rate for each song must be updated within
    score table. Priority: High Page 35 4.3.2.4 Score Table Summary: This
    system is used by family users and teachers. After using Karaoke Panel,
    depends on the similarity of words that recorded between original file and
    recorded file, each user will get a success rate and number of words that
    pronounce correctly for each song by displaying in the table. Actor:
    Teacher, Family User Precondition: Family user and teacher can run Karaoke
    Panel at least one time before opening score table. Basic Sequence: 1.
    Family user can see the success rate for each user by selecting “Select
    User” button in the “View Score Table” link in the application. 2. Teacher
    can see the success rate for each class by selecting “Select Class” button
    in the “View Score Table” link in the application. 3. Teacher can see the
    success rate for each student by selecting “Select Student” button in the
    “View Score Table” link in the application. Exception: Application may not
    find any connection to the database that list of scores. Post Condition:
    None. Priority: Medium Page 36 4.3.3 Activity Diagram Figure 4 Activity
    Diagram Page 37 4.3.4 Database Diagram Figure 5 Database Diagram 4.3.5 User
    Interfaces The GUI design is an interface design aimed at the ideal use of
    the system by the actors. There are 3 user inputs in this design. These
    inputs are; Teacher User, Family User and Admin. In Teacher User, there are
    4 subsystems including Main Menu, Karaoke Panel, Classes and View Score
    Table. The main menu is the start page of the program. On this screen, the
    user can login, view how the program will be used, and terminate the
    program. Teachers can access the Karaoke Panel after login into the system.
    If the student who is singing is registered in the system, it is selected
    from the registration list. This panel provide can listen to the song, see
    the lyrics simultaneously and record the singed song. These operations are
    enriched with an animation. When teachers want to add a new class, they can
    create a new class by pressing the 'create class' button on the screen. The
    classes they create are created automatically by their own account. They
    can add the classes they choose by selecting the students who are
    registered on the system. Teachers can view past scores of students by
    clicking on the 'View Score Table' button. Family User consists of 4
    subsystems. These; Main menu, Karaoke Panel, Update Personal Information
    and View Score Table systems. The section that differs from the teacher
    entry is the Update Personal Information page. Other sections have the same
    function. Family User cannot create a New Family or Class. They can only
    change the information of the people in the account given to them. Page 38
    Admin is the end user login. Admin login is allowed to 2 important
    subsystems. There are 3 different transactions in Account section. These
    operations include adding students, deleting students and updating
    students. Admin can create a new student record by pressing the 'Add New
    Student' button. For each student created, the system automatically
    generates a new id (depending on the selected school). Likewise, pressing
    the 'Delete Student' Button will delete the student information and the
    deleted id will become available again. The main reason why the Songs
    system belongs to the Admin Entry is that the song's infrastructure and
    vocal separation process is performed. This is done by the system after the
    'Add Songs' button is pressed. At the end of the process, the 'Add Lyrics'
    button is pressed and a Text File can be added. 4.3.5.1 View Score Table
    This system calculates the percentage of correctly matched audio
    frequencies and the percentage of correctly matched lyrics. This system
    calculates the percentage of correctly matching lyrics. After calculating
    the correctness of the words in the text file added to the 'Add Lyrics'
    Button in the Admin User interface, they are processed in the 'View Score
    Table'. 4.3.5.2 Sound Processing All the functional requirements of the
    Karaoke Program are realized in this system. The Sound Processing system
    has 4 subsystems. These are Background Subtraction, Record, Speech-To-Text
    and Comparison. As a result of the 'Add Songs' operation on the Admin User
    side, the background is separated from the vocal. When the karaoke program
    starts, recording automatically begins to record the sound from the
    microphone. The sound from the microphone is converted to text
    simultaneously. The converted text file is compared with the text file in
    which the original words are found. 4.3.5.3 Animation Design In the
    animation system, the lyrics are displayed synchronously with the music.
    Page 39 4.3.5.4 Song Processing As a result, songs are sung on to the
    infrastructure and words are recorded. As a result of this, on the
    background is singed and words are recorded. The sphinx library is used to
    turn voices into words. How to add the Sphinx library is simple in the
    following screen picture. Figure 6 Adding Sphinx library to the build path
    [5] Sphinx-4 has 3 high-level recognition interfaces, LiveSpeechRecognizer,
    StreamSpeechRecognizer and SpeechAligner. Sphinx normally translates
    instantly, but unlike Sphinx, we do speech recognition on the previously
    recorded song. After the Speech to text operation, words are processed in a
    different text file. At the end of the processing, the words saved as a
    string are compared with the words in the original text. The result of the
    comparison is scored and added to the user's past score list. Page 40 5.
    Conclusions This report includes full information about our senior project
    that is “Development of a Karaoke Application for Language Learning”. Aim
    of this project provide to learn English to children who are kindergarten
    level and elementary school level with using karaoke education tool
    application that is based on the natural language learning process. We were
    in-depth investigation about related works, usable tools, usable source and
    programming language for our senior project. We analyzed the karaoke
    applications used nowadays and methods of speech recognizing needed to
    control the correct pronunciation. After completing research part, we
    decided with our supervisor to the project requirements and we prepared the
    SRS report within the scope of these requirements. After specify
    requirements, we explained meeting problems and their solution methods for
    developing this application in our SDD report. Result of our research shows
    that we have seen all of them remains in the trial phase, even though the
    karaoke applications that look at the correct pronunciation. Our aim is to
    develop karaoke that work properly and to use it for language learning.
    Acknowledgement We are grateful to Assist. Prof. Dr. A. Nurdan Saran due to
    helping to us in every steps of our project. References • [1] Atmaca, G.
    (2014, November 04). AGILE YAKLAŞIM VE SCRRUM YÖNTEMİ. Retrieved December
    9, 2017, from KoçSistem:
    https://www.kocsistem.com.tr/agle-yaklasm-ve-scrum-yontem/ • [2] CMU
    Sphinx. (2017). Sphinx. Retrieved December 1, 2017, from System
    Requirements- Sphinx- Guide 0.23.1 Documentation:
    https://developer.parrot.com/docs/sphinx/system-requirements.html • [3]
    Ubuntu. (2017, October 3). Ubuntu Documentation. Retrieved December 1,
    2017, from Installation/System Requirements:
    https://help.ubuntu.com/community/Installation/SystemRequirements Page 41 •
    [4] Atmaca, G. (2014, September 04). Koç Sistem. Retrieved December 12,
    2017, from AGILE YAKLAŞIMI VE SCRUM YÖNTEMİ | Koç Sistem:
    https://www.kocsistem.com.tr/agle-yaklasm-ve-scrum-yontem/ • [5] CMUSphinx.
    (2017, October 13). CMUSphinx Open Source Speech Recognition. Retrieved
    December 14, 2017, from Building an application with sphinx4- CMUSphinx
    Open Source Speech Recognition:
    https://cmusphinx.github.io/wiki/tutorialsphinx4/ • [6] Java. (2017,
    December 30). Java. Retrieved December 30, 2017, from What is Java
    technology and why do I need it?
    https://www.java.com/en/download/faq/whatis_java.xml • [7] Lamere, P.,
    Kwok, P., Gouvêa, E., Raj, B., Singh, R., Walker, W., . . . Wolf, P.
    (2003). THE CMU SPHINX-4 SPEECH RECOGNITION SYSTEM. IEEE Intl. Conf. on
    Acoustics, Speech and Signal Processing, Vol. 1. Retrieved December 15,
    2017, from
    https://pdfs.semanticscholar.org/5064/c602c3a57f4e6f1e4c8f8fb137384c5d41a7.
    pdf • [8] Oracle. (2017, September 18). Oracle Java Documentation.
    Retrieved December 16, 2017, from About the Java Technology (The Java™
    Tutorials) &gt;Getting Started&gt; The Java Technology Phenomenon:
    https://docs.oracle.com/javase/tutorial/getStarted/intro/definition.html •
    [9] Aslam, M. (2016. September 10). Java, Procurity Posts, Programming&gt;
    Make your own Voice Command App using Java and Sphinx4from
    https://procurity.wordpress.com/2016/09/10/make-your-own-voice-command-appusing-java-and-sphinx4/
    • [10] Yingling, S. (2014. May 20). Venture-TheSphinxTeam/Sphinx&gt;
    Project Management Subscription System from
    https://github.com/Venture-TheSphinxTeam/Sphinx • [11] San, S. (2016,
    September 12). SarutaSan72/Yass. Retrieved January 10, 2018, from
    SarutaSan72/Yass
</p>