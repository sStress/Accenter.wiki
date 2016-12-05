Tested on linux.  
Run with:

    perl -C accent.bat file_name.txt  

Will output two files:  
file_name.acc.txt - file containing accentuated text in Polyakov's format (see Accenter.txt)  
file_name.acc.txt.ours - file containing our stress data in format "x,y,?", where x - beginning of a "syllable", y - length of that syllable, ? - stress marker.