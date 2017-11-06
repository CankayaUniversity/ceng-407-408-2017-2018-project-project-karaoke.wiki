
# Introduction
In our today’s world, being able to use and learn language effectively is one of great skill that any whom may have. In order to gain this skill, how early that person started studying and focusing the language is vital importance. Because of our learning and understanding natures and habits, the older we get, the longer it takes to learn language. In that case, our project aims to teach language to the certain target audience by using Karaoke application. By using our Karaoke software, each child will have the ability to recognize and pronounce words in the right way by repeating and listening the songs that appropriate for their age provided by our Karaoke software.
In this report, we discuss and explained methods, formulas, functions based on our research results about speech recognition steps and process which includes, separation of original recorded file to the music or acoustic segment file and voice segment file (background subtraction), examine the speech and analyze the voice segment file methods (feature extraction) and analysis of final data.
# BACKGROUND SUBTRACTION ON SOUND FILES
The problem of locating the beginning and end of a speech utterance in a background of noise or other
acoustic signals are important in many areas of speech processing. In particular, based on our project,
avoiding background sounds as speech inputs when speech is present. When a player sings a song on
our karaoke game, the system will record the user's voice with the background acoustic sounds. In
order to examine and analyze the recorded voice with the original song so that comparison can be
done, extraction of the background sounds is essential. In that case, based on our research by
analyzing the existed solutions and projects, there are some techniques and algorithms that might help
us to find a solution for this particular problem.
## 1.REPEAT (Repeating Pattern Extraction Technique)
The first method that comes up in front of us is REPET (Repeating Pattern Extraction Technique) Zafar
Rafii and Bryan Pardo from IEEE. Authors' design and solution for that specific problem which is
separating the voice sound based on very simple, but effective logic, repeating pattern. For each
song, singing voice and background music present itself with different repeating patterns in the song.
The core idea is to find the repeating patterns in the audio and extract repeating music background by
removing the non-repeating elements [1,2]. Even though both voice and background acoustic present
itself with a harmony that actually makes it a song, difference between singing voice and the music is
undeniable and useful for the separation of voice from music.
This method also used by a different project with the same idea by Tengli Fu from Scholl of Electrical
and Computer Engineering of Cornell University. The effectiveness of the algorithm is based on the
repeating pattern. It means that the more repeating pattern is in the background music in the recorded
sound, the more effectively this algorithm works. Based on the result of the testing this algorithm, it could
produce the separated voice witch average 17.1% pollution by the other channel that is also 5: 1.71
suppression [1].
