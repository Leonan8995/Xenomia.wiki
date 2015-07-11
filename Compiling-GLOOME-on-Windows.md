For the most part, the process of compiling GLOOME is identical to the process of compiling ZDoom or GZDoom.
Thus, most of the information [in this ZDoom wiki article](http://zdoom.org/wiki/Compile_ZDoom_on_Windows) will apply to GLOOME as well.

However, there are a few differences to note
* GLOOME does not use FMOD, instead you will need to grab [OpenAL Soft](http://kcat.strangesoft.net/openal.html#download)
* As GLOOME currently uses an older version of the GZDoom renderer (in order to maintain compatibility with many users' machines), you will additionally need to grab a copy of [GLEW](http://glew.sourceforge.net/)
* Lastly, you will need libsndfile (and optionally libmpg123). A development version of this library seems to be rather difficult to find, so you can download it [here](https://dl.dropboxusercontent.com/u/70702956/libsndfile.zip)