# ZOR: A custom built text editor

zor is a custom text editor built completely in C  
why not use vim or nano? because yes  

now let us C  

## build logs

**project status:** INCOMPLETE  

---

### log1  
- reading keypresses by the user  
- turned off echoing using termios  
- made a raw mode which turns off echoing and canonical mode, and make things back to default once i exit the program.  
- turned off ctrlC (stop program), ctrlZ (send prog to bg), ctrlS (stop input), ctrlQ(restart input)  
- fixed ctrlM and enter to show 13 instead of 10  
- turned off output processing (carriage returns)  
- set a timeout for read to display 0 when no key is pressed  
- used perror for error handling to display error  
