import matplotlib.pyplot as plt
from tkinter import filedialog
import sounddevice as sd
import tkinter as tk
import numpy as np
import librosa
import random
import cmath
import wave
import wave
import os

#creating a class to store all the connected functions
class App():
    def __init__(self):
        #initialise main window 
        self.window = tk.Tk()
        #create geometry similar to phone screen 
        self.window.geometry("390x560")
        #main background to be white like specified in design 
        self.window.configure(bg = "white")
        #initialised for later storage of the file and sounds selected  
        self.file_name = ""
        self.audio_data = []
        self.selected_choices = []
        #initialised for later use in displays 
        self.file_confirmation = None
        self.rejected = None
        self.start_recording = None
        self.return_file = None
        
        #newly introduced for feedback in the return menu 
        self.give_feedback = None
        self.time_locations = None
        self.sound_occ = None
        self.seconds = []

        #used for continuous audio modification 
        self.stop_recording = None
        temp_list = np.zeros(32768)
        temp_list[0] = 1 
        self.network = Network(temp_list)
        self.network.load_parameters_from_file("network_parameters.npz")
        self.network.load_freq_association_list("freq_association_file.npz")
        
        for i in range(25):
            #normalise the freq association list by dividing by the max value
            #this sorts out each one in terms of a "probability"
            self.network.freq_association_list[i] = self.network.freq_association_list[i] / np.max(self.network.freq_association_list[i])

        #used for the automatic sampling process to determine how long it should listen for 
        self.duration = 0.1
        
        #list of options of sounds  
        self.daily_natural_sounds = [
            "Talking",
            "Whispering",
            "Shouting",
            "Laughing",
            "Crying",
            "Coughing",
            "Normal breathing",
            "Heavy breathing",
            "Snoring",
            "Chewing",
            "Swallowing",
            "Lip-smacking",
            "Walking + running",
            "Dogs barking",
            "Cats meowing",
            "Birds singing + tweeting",
            "Rainfall",
            "Wind blowing",
            "Washing machine",
            "Refrigerator hum",
            "Car engines",
            "Drills",
            "Hammers",
            "Sirens: Ambulance, police",
            "White Noise: Static, fan sounds"]

        #copy required for return file feedback 
        self.daily_natural_sounds_copy = [
            "Talking",
            "Whispering",
            "Shouting",
            "Laughing",
            "Crying",
            "Coughing",
            "Normal breathing",
            "Heavy breathing",
            "Snoring",
            "Chewing",
            "Swallowing",
            "Lip-smacking",
            "Walking + running",
            "Dogs barking",
            "Cats meowing",
            "Birds singing + tweeting",
            "Rainfall",
            "Wind blowing",
            "Washing machine",
            "Refrigerator hum",
            "Car engines",
            "Drills",
            "Hammers",
            "Sirens: Ambulance, police",
            "White Noise: Static, fan sounds"]
          
        
        
    #used to clear the screen simply 
    def clear_window(self):
        #loops through all available widgets 
        for widget in self.window.winfo_children():
            #destroys the widget
            widget.destroy()







    #used to display the starting menu 
    def display_menu(self):

        #event decider list used to store result of the button clicked 
        event_decider = [None]

        #function used to update the event decider list for the file option 
        def confirm_file():
            event_decider[0] = "file"
            option_file.config(relief = "sunken")
            option_auto.config(relief = "raised")

        #function used to update the event decider list for the continuous option 
        def confirm_auto():
            event_decider[0] = "auto"
            option_file.config(relief = "raised")
            option_auto.config(relief = "sunken")

        #function used when the "continue" button is pressed to determine 
        #which process will occur  
        def next_event():
            #checks if file option chosen 
            if event_decider[0] == "file":
                #uses a class function to continue with the file option 
                self.file_display_menu()
            #checks if continuous option chosen 
            if event_decider[0] == "auto":
                #uses a class function to continue with continuous option 
                self.auto_display_menu()

        #clears window to keep it fresh in case being returned to 
        self.clear_window()
        #creates a label for the main title 
        title = tk.Label(
            text = "AI Audio Editor",
            fg = "black",
            bg = "#a6caec", #hexadecimal code for light blue colour from my design section 
            width = 20, 
            height = 5,
            bd = 5, #creates a border of thickness 5 
            relief = "ridge") #border type chosen so as to portray stability
            
        #places title message 
        title.place(x = 10 , y = 10) 

        #greeting label chosen towards centre of screen 
        greeting = tk.Label( 
            text = 'Welcome to the Artificially Intelligent noise clean-up software.' +
            ' Please select between "Continuous Audio Modification" and "Audio File Modification"',
            fg = "black", 
            bg = "white", 
            width = 30,
            height = 5,
            wraplength = 200, #ensures the text doesn't exceed the size of the label box 
             bd = 5,
            relief = "ridge") #border chosen to portray stability 
        
        #placed approximately in the middle 
        greeting.place(x = 86, y = 175)
        
        
        #first button created created for audio file modification 
        option_file = tk.Button(
            text = "Audio File Modification",
            fg = "black",
            bg = "#a6caec", #light blue colour used in design 
            width = 20,
            height = 5,
            wraplength = 100, #ensures text wraps round appropriately 
            bd = 5,
            relief = "raised", #border chosen to be like a button 

            command = confirm_file) #the file confirmation function is activated once pressed 

        #placed slightly to the left and to the bottom 
        option_file.place(x = 200, y = 350) 

        #second button created for continuous audio modification 
        option_auto = tk.Button(
            text = "Continuous Audio Modification",
            fg = "black",
            bg = "#a6caec", #light blue colour used in design 
            width = 20,
            height = 5,
            wraplength = 100, #ensures text wraps round appropriately 
            bd = 5,
            relief = "raised", #border chosen to be like a button 

            command = confirm_auto) #the autonomous confirmation function is activated once pressed 

        #placed slightly to the right and to the bottom
        option_auto.place(x = 30, y = 350)

        #continue button created 
        continue_button = tk.Button(
            text = "Continue",
            fg = "black",
            bg = "#8ed973", #same shade of green chosen in design section 
            width = 12,
            height = 2,

            command = next_event) #the confirmation function for the next event
                                  #activated when pressed
        
        #place button to the bottom right 
        continue_button.place(x = 250, y = 500)

        #first screen displayed so function of the class where the window is run  
        self.window.mainloop()











    #used to display the file upload option screen 
    def file_display_menu(self):
        #clears the window to get rid of the main display menu 
        self.clear_window()
        
        #same label created as earlier for main title screen 
        title = tk.Label(
            text = "AI Audio Editor",
            fg = "black",
            bg = "#a6caec", #light blue colour from my design section 
            width = 20, 
            height = 5,
            bd = 5, #creates a border of thickness 5 
            relief = "ridge") #border type chosen so as to portray stability 

        #placed in the same location as before 
        title.place(x = 10 , y = 10)

        #subtitle label created 
        subtitle = tk.Label(
            text = "Audio File Modification",
            fg = "black",
            bg = "#a6caec", #light blue colour from my design section 
            width = 20, 
            height = 3,
            bd = 5, #creates a border of thickness 5 
            relief = "ridge") #border type chosen as to portay stability 

        #placed towards the right like in my design section 
        subtitle.place(x = 200, y = 25)

        self.file_confirmation = tk.Label(
                    #new addition to confirm file selected
                    #splices the text with the name of the selected file
                    text = "Selected file:   " + self.file_name,  
                    bg = "#8ed973", #same green chosen as the continue button 
                    bd = 5, 
                    relief = "ridge") # portrays stability

        #placed under the browse files and enter file options 
        self.file_confirmation.place(x = 35, y = 350)

        #simple text label to prompt a file name entry
        #seperated from text entry to prevent it being deleted accidentally  
        file_entry_pretext = tk.Label(
            text = "Enter name of file: ",
            width = 14, #chosen width for the fixed text
            bd = 5,
            relief = "ridge") #portrays stability 

        #created file name text entry       
        file_entry = tk.Entry(
            width = 29,
            bg = "#F0F0F0", #natural grey of tkinter chosen
            bd = 5, 
            relief = "ridge") #portrys stability 
        
        #both placed appropriately such that they connect and cover the screen 
        file_entry.place(x = 140, y = 270)
        file_entry_pretext.place(x = 36, y = 270)

        
        #function created to get the file from the entry box
        #and determine whether the file exists or is compatible 
        def submit_file():
            #file name obtained from the entry box 
            file_name = file_entry.get()
            #updated globally using the class 
            self.file_name = file_name
            
            #if statement for if the file exists 
            if os.path.exists(file_name):
                #chosen as the compatible files with librosa 
                if ".wav" in file_name or ".mp3" in file_name or ".flac" in file_name or ".ogg" in file_name:

                    #initialised as None but otherwise created then  
                    if self.rejected:
                        #destroys widget as not necesary 
                        self.rejected.destroy()
                    #initialised as None but created outside function  
                    if self.file_confirmation:
                        #destroys widget for future re-creation 
                        self.file_confirmation.destroy()

                    #creates an updated confirmation label which includes
                    #the new name of the file in the same format as before 
                    self.file_confirmation = tk.Label(
                            text = "Selected file:   " + self.file_name,
                            bg = "#8ed973",  
                            relief = "ridge",
                            bd = 5)
                    #placed in the same spot 
                    self.file_confirmation.place(x = 35, y = 350)
                    
                #if the file is not compatible with librosa then this otherwise occurs 
                else:
                    #initialised as None but otherwise created then 
                    if self.rejected:
                        #destroys widget for future re-creation 
                        self.rejected.destroy()

                    #creates an updated rejected message 
                    self.rejected = tk.Label(
                        #text chosen to express that the file chosen is incompatible 
                        text = "File type not compatible", 
                        bg = "#ff0000", #same red colour chosen as the back button in design   
                        relief = "ridge", #portrays stability 
                        bd = 5)
                    #placed to the right of the file selection and under the file selection 
                    self.rejected.place(x = 190, y = 300)
                    
            #for if the file does not exist
            else:
                #initialised as None but if otherwise created 
                if self.rejected:
                    #destroys widget for futre re-creation 
                    self.rejected.destroy()

                #creates an updated rejected message 
                self.rejected = tk.Label(
                    #text chosen to express that the file chosen doesn't exist 
                    text = "File does not exist",
                    bg = "#ff0000", #same red colour as the back button in design 
                    relief = "ridge", #portrays stability 
                    bd = 5)
                #placed slightly to left of other rejection message so they allign 
                self.rejected.place(x = 223, y = 300)

        #submit button created to confirm the file typed up   
        submit_button = tk.Button(
            text = "Submit file name",
            command = submit_file) #when the button is pressed, the function
                                   #that evaluates the file name entered is correct 

        #placed under the file name entry 
        submit_button.place(x = 35, y = 300)

        ######################################### 

        #created to allow an easy peruse of all available files 
        def browse_files():
            #file path obtained using a tkinter import 
            audio_file_path = filedialog.askopenfilename( 
                #prompt to select a file 
                title = "Select a file", 
                #displays only the audio files, and only those of compatible types with librosa   
                filetypes = [("Audio Files", "*.wav;*.mp3;*.flac;*.ogg")]) 

            #if a file has been selected 
            if audio_file_path:
                #extracting the file name from the file path 
                file_name = ""
                N = len(audio_file_path) #finds length of file path
                i = 1
                appending = True
                #used to loop backwards to find file name 
                while appending: #loops while appending is true 
                    letter = audio_file_path[N - i] 
                    if letter != "/": #stops when the file name has ended 
                        file_name += letter #adds letter to the file name string 
                        i += 1 #increments to next letter otherwise 
                    else:
                        #once called, file name has ended so loop must be broken 
                        appending = False
                #reverses string to obtain file name 
                file_name = file_name[::-1]
                self.file_name = file_name 

                #initialised as None but if oxtherwise created 
                if self.file_confirmation:
                    #destroys widget for future re-creation 
                    self.file_confirmation.destroy()

                #uses the same process as earlier to update the selected file choice 
                self.file_confirmation = tk.Label(
                    text = "Selected file:   " + self.file_name,
                    bg = "#8ed973",
                    relief = "ridge",
                    bd = 5)
                #placed in the same place as previously 
                self.file_confirmation.place(x = 35, y = 350)

        #creates a button that will open files for selection 
        select_file_button = tk.Button(self.window,
                                       text = "Browse Files",
                                       #once pressed calls the function to
                                       #select the desired file 
                                       command = browse_files)
        
        #placed towards the centre above the text entry for file names
        select_file_button.place(x = 143, y = 200)
            
        
        #########################################

        #function to add selected sounds to the removal list 
        def add_selection():
            #in case there is no value to the variable 
            try:
                #the selected option has it's value obtained from the variable 
                selected_option = selected_var.get()
                #checks if the sound has alread been selected 
                if selected_option[len(selected_option)-1] == "🗸" :
                    #finds location of value in list of starting options  
                    position = self.daily_natural_sounds.index(selected_option)
                    #updates drop-down menu to remove sound from
                    #selection by getting rid of the tick  
                    self.daily_natural_sounds[position] = selected_option[:len(selected_option)-1]
                    #removes the sound from the selected choices 
                    self.selected_choices.remove(selected_option[:len(selected_option)-1])
                    #creates an updated option menu with the new selection of options 
                    dropdown = tk.OptionMenu(self.window,
                                             selected_var, #assigns chosen option to selected_var
                                             *self.daily_natural_sounds) #splits into selection of options 
                    #placed in the same place as original
                    dropdown.place(x = 35, y = 400)
                    #re-set title of display to the same as it was before 
                    selected_var.set("Category/ Categories of sound to be removed: ") 

                #for if the option has not already been selected 
                elif selected_option not in self.selected_choices:
                    #finds location of value in list of starting options 
                    position = self.daily_natural_sounds.index(selected_option)
                    #update options with the tick 
                    self.daily_natural_sounds[position] = selected_option + "🗸" 
                    #the selected choice list is updated with the new option chosen 
                    self.selected_choices.append(selected_option)
                    #creates an updated option menu with the new selection of options 
                    dropdown = tk.OptionMenu(self.window,
                                             selected_var, #assigns chosen option to selected_var
                                             *self.daily_natural_sounds) #splits into selection of options to be cosen from 
                    #placed in the same place as original 
                    dropdown.place(x = 35, y = 400)
                    #re-set title of display to the same as it was before  
                    selected_var.set("Category/ Categories of sound to be removed: ")
            #in case nothing selected 
            except:
                #keep title of display the same 
                selected_var.set("Category/ Categories of sound to be removed: ") 
                return

        #creates a variable that will be given a value from the drop-down menu 
        selected_var = tk.StringVar()
        #set for the display title as a prompt 
        selected_var.set("Category/ Categories of sound to be removed: ") 

        #creates a drop-down menu 
        dropdown = tk.OptionMenu(self.window,
                                 selected_var, #variable that the result of the drop-down menu will be assigned to 
                                 *self.daily_natural_sounds) #splits into selection of options to be chosen from
        
        #placed to the left and further down the screen  
        dropdown.place(x = 35, y = 400)

        #creates a button to confirm the option chosen 
        add_button = tk.Button(self.window,
                               text = "Add Selection",
                               width = 13,
                               command = add_selection) #uses the add_selection function to add
                                                        #the choices to the selcted choice list
        #places the button just below the drop-down menu
        add_button.place(x = 35, y = 430)
        #creates the list of selected choices 
        
            
        #########################################

        def confirm_file():
            if self.file_name != "output_audio.wav" and self.file_name != "":
                self.file_return_menu()
            else:
                return
            #librosa loads the file using librosa
            self.audio_data, frame_rate = librosa.load(self.file_name, sr = None)
            #normalises the data by dividing the entire audio sample by the maximum magnitude present 
            self.audio_data = self.audio_data / np.max(np.abs(self.audio_data))

        #continue button created 
        continue_button = tk.Button(
            text = "Continue",
            fg = "black",
            bg = "#8ed973",#same shade of green chosen in design section
            width = 12,
            height = 2,
            command = confirm_file) #the return file display screen
                                             #shown when pressed 
        
        #place the continue button in the same place as the title display screen 
        continue_button.place(x = 250, y = 500)

        #back button created 
        back_button = tk.Button(
            text = "Back",
            fg = "black",
            bg = "#ff0000", #same red used as in design section 
            width = 12,
            height = 2,
            command = self.display_menu) #returns the title display screen
                                         #shown when pressed
        #placed at the same height as the continue button but to the left 
        back_button.place(x = 10, y = 500) 








        
    
    def auto_display_menu(self):
        #clears the window to get rid of the main display menu 
        self.clear_window()
        
        #same label created as earlier for main title screen 
        title = tk.Label(
            text = "AI Audio Editor",
            fg = "black",
            bg = "#a6caec", #light blue colour from my design section 
            width = 20, 
            height = 5,
            bd = 5, #creates a border of thickness 5 
            relief = "ridge") #border type chosen so as to portray stability 

        #placed in the same location as before 
        title.place(x = 10 , y = 10)
        
        #subtitle label created 
        subtitle = tk.Label(
            text = "Continuous Audio Modification",
            fg = "black",
            bg = "#a6caec", #light blue colour from my design section 
            width = 20,
            wraplength = 70, #ensures the text doesn't exceed the size of the label box
            height = 3,
            bd = 5, #creates a border of thickness 5 
            relief = "ridge") #border type chosen as to portay stability 

        #placed towards the right like in my design section 
        subtitle.place(x = 200, y = 25)
        
        #function to add selected sounds to the removal list 
        def add_selection():
            #in case there is no value to the variable 
            try:
                #the selected option has it's value obtained from the variable 
                selected_option = selected_var.get()
                #checks if the sound has alread been selected 
                if selected_option[len(selected_option)-1] == "🗸" :
                    #finds location of value in list of starting options  
                    position = self.daily_natural_sounds.index(selected_option)
                    #updates drop-down menu to remove sound from
                    #selection by getting rid of the tick  
                    self.daily_natural_sounds[position] = selected_option[:len(selected_option)-1]
                    #removes the sound from the selected choices 
                    self.selected_choices.remove(selected_option[:len(selected_option)-1])
                    #creates an updated option menu with the new selection of options 
                    dropdown = tk.OptionMenu(self.window,
                                             selected_var, #assigns chosen option to selected_var
                                             *self.daily_natural_sounds) #splits into selection of options 
                    #placed in the same place as original
                    dropdown.place(x = 35, y = 300)
                    #change drop-down menu to be light blue like in design  
                    dropdown.config(bg = "#a6caec",
                                    fg = "black",
                                    activebackground = "#a6caec",
                                    activeforeground = "#a6caec")
                    #re-set title of display to the same as it was before 
                    selected_var.set("Category/ Categories of sound to be removed: ") 
                #for if the option has not already been selected 
                elif selected_option not in self.selected_choices:
                    #finds location of value in list of starting options 
                    position = self.daily_natural_sounds.index(selected_option)
                    #update options with the tick 
                    self.daily_natural_sounds[position] = selected_option + "🗸" 
                    #the selected choice list is updated with the new option chosen 
                    self.selected_choices.append(selected_option)
                    #creates an updated option menu with the new selection of options 
                    dropdown = tk.OptionMenu(self.window,
                                             selected_var, #assigns chosen option to selected_var
                                             *self.daily_natural_sounds) #splits into selection of options to be cosen from 
                    #placed in the same place as original 
                    dropdown.place(x = 35, y = 300)
                    #change drop-down menu to be light blue like in design 
                    dropdown.config(bg = "#a6caec",
                                    fg = "black",
                                    activebackground = "#a6caec",
                                    activeforeground = "#a6caec")
                    #re-set title of display to the same as it was before  
                    selected_var.set("Category/ Categories of sound to be removed: ")
            #in case nothing selected 
            except:
                #keep title of display the same 
                selected_var.set("Category/ Categories of sound to be removed: ") 
                return
            
        
        #creates a variable that will be given a value from the drop-down menu 
        selected_var = tk.StringVar()
        #set for the display title as a prompt 
        selected_var.set("Category/ Categories of sound to be removed: ") 

        #creates a drop-down menu 
        dropdown = tk.OptionMenu(self.window,
                                             selected_var, #assigns chosen option to selected_var
                                             *self.daily_natural_sounds) #splits into selection of options to be cosen from 
                    #placed in the same place as original 
        dropdown.place(x = 35, y = 300)
                    #change drop-down menu to be light blue like in design 
        dropdown.config(bg = "#a6caec",
                                    fg = "black",
                                    activebackground = "#a6caec",
                                    activeforeground = "#a6caec")
                    #re-set title of display to the same as it was before
                    #creates a button to confirm the option chosen
                    
        add_button = tk.Button(self.window,
                               text = "Add Selection",
                               width = 13,
                               command = add_selection) #uses the add_selection function to add
                                                        #the choices to the selcted choice list
        add_button.config(bg = "#a6caec",
                                    fg = "black",
                                    activebackground = "#a6caec",
                                    activeforeground = "#a6caec")
        
        #places the button just below the drop-down menu
        add_button.place(x = 35, y = 340)
        #creates the list of selected choices 
        
        ######################################

        #function created for recording sound and playing it back to the user 
        def recordnplay_sound():

            #referenced for adjusting parameters to find optimal duration of time 
            duration = self.duration * 5
            frame_rate = 22050 # used within my neural network, avoids re-sampling 
            audio_data = sd.rec(int(duration*frame_rate), #number of frames required 
                                samplerate = frame_rate, #sample rate identical to frame rate 
                                channels = 1, #mono audio to prevent issues with librosa 
                                dtype = "float32") #assigns the data type to be float 32
            sd.wait() #waits whilst sampling process takes place
            sd.play(audio_data) 
            #normalises the data by dividing the entire audio sample by the maximum magnitude present 
            audio_data = audio_data / np.max(np.abs(audio_data))
            #converts audio data into a NumPy array 
            audio_data = np.array(audio_data, dtype = "float32")
            #returns audio data 
            return audio_data 











        def continuous_recording():
            #create an audio list for external access and concurrent processing 
            audio_list = []

            #referenced for adjusting parameters to find optimal duration of time 
            duration = self.duration * 5
            frame_rate = 22050 # used within my neural network, avoids re-sampling 

            #used for maintaining a loop 
            boolean = True
            
            self.stop_recording = tk.Button(
                text = "Pause ||", #display to look like a pause button 
                bg = "#a6caec", #same colour as in design 
                command = stop_sound) #calls the function that records sound
                                      #and plays it back when pressed
            #placed to the right of the "playing" label
            self.stop_recording.place(x = 250, y = 250)
            

            #used to create an initial audio data 
            audio_data = recordnplay_sound()
            #appends to list for easy storage and access 
            audio_list.append(audio_data) 

            #loops whilst boolean is True 
            while boolean:
                #assigns this temporary audio data to the first value from the audio_list 
                audio_data1 = audio_list[0]

                #creates ann instaance of the class with the audio data and frame rate assigned 
                audio = AudioProcessor(None, audio_data1)
                audio.audio_data, audio.frame_rate = audio_data1, 22050

                #using same process as from recordnplay_sound function to record whilst processing on previous audio occurs 
                audio_data = sd.rec(int(duration*frame_rate), #number of frames required 
                                samplerate = frame_rate, #sample rate identical to frame rate 
                                channels = 1, #mono audio to prevent issues with librosa 
                                dtype = "float32") #assigns the data type to be float 32

                #processes audio to pad it to 32768 values 
                audio.process_audio(32768)
                #assigns the processed modded_fft to fft_result 
                fft_result = audio.modded_fft

                #self.return_file.modded_fft_result = fft_result
                #fft_result = self.return_file.apply_filter(fft_result)
                
                #input layer is absolute value of the fft result 
                self.network.input_layer = np.abs(fft_result)
                #forward pass of the input layer 
                result = self.network.forward()
                #finds appropriate index of sound
                desired_sound_index = np.argmax(result)
                #provides idea of sound 
                temp = self.daily_natural_sounds[desired_sound_index] 
                print(temp)
                
                #if sound identified in the list of selected sounds to be removed then it is removed
                if "🗸" in temp:
                    #update the fft once the appropriate frequencies have been removed 
                    new_fft_result = audio.remove_freqs(desired_sound_index, fft_result, self.network.freq_association_list)
                    
                else:
                    new_fft_result = fft_result
                    
                #ifft performed to obtain new audio data with only real part obtained 
                new_audio_data = np.real(audio.ifft(new_fft_result))
                #normalises the data obtained 
                new_audio_data = new_audio_data / np.max(new_audio_data)
                #stops audio being recorded/ waits until end
                #play the audio back only to the original duration of time
                print(new_audio_data) 
                sd.play(new_audio_data[:len(audio_data1)], 22050)
                #waits until it has finished playing

                #normalises the data by dividing the entire audio sample by the maximum magnitude present 
                audio_data = audio_data / np.max(np.abs(audio_data))
                #converts audio data into a NumPy array 
                audio_data = np.array(audio_data, dtype = "float32")
                audio_list[0] = audio_data

                #waits until audio finished playing
                sd.wait()
                boolean = False 



        def stop_sound():
            #used to end loop 
            boolean = False
            #destroys pause widget if it exists 
            if self.stop_recording:
                self.stop_recording.destroy()             

            
        #start recording button created 
        self.start_recording = tk.Button(
            text = "Start ▶",
            bg = "#a6caec", #same colour as in design 
            command = continuous_recording) #calls the function that records sound
                                         #and plays it back when pressed
        #placed to the right of the "playing" label 
        self.start_recording.place(x = 250, y = 250)

        


        #home button created 
        home_button = tk.Button(
            text = "Home",
            fg = "black",
            bg = "#8ed973",#same shade of green chosen in design section
            width = 12,
            height = 2,
            command = self.display_menu) #the display screen shown when pressed  
        
        #place the continue button in the same place as the title display screen 
        home_button.place(x = 250, y = 500)
        #########################################

        


        

    #function created to display the result of the file that was uploaded 
    def file_return_menu(self):
        #clears the window to get rid of the main display menu 
        self.clear_window()
        
        #same label created as earlier for main title screen 
        title = tk.Label(
            text = "AI Audio Editor",
            fg = "black",
            bg = "#a6caec", #light blue colour from my design section 
            width = 20, 
            height = 5,
            bd = 5, #creates a border of thickness 5 
            relief = "ridge") #border type chosen so as to portray stability
        

        #placed in the same location as before 
        title.place(x = 10 , y = 10)

        #subtitle label created 
        subtitle = tk.Label(
            text = "Audio File Modification",
            fg = "black",
            bg = "#a6caec", #light blue colour from my design section 
            width = 20, 
            height = 3,
            bd = 5, #creates a border of thickness 5 
            relief = "ridge") #border type chosen as to portay stability 

        #placed towards the right like in my design section 
        subtitle.place(x = 200, y = 25)

        #secondary subtitle to display what the return file display is for 
        subtitle_2_button = tk.Label(
            text = "Play Audio File or Video File", #text used to prompt user 
            width = 37,
            bg = "#a6caec", # same colour as used elsewhere in design 
            bd = 5,
            relief = "ridge") #presents stability
        
        subtitle_2_button.place(x = 35, y = 130) #placed directly in the centre towards the top 
        subtitle_2_button.configure(font = ('Aptos Bold', 10)) # presented as very bold











        #use to create instance of class for file 
        return_file = AudioProcessor(self.file_name, None)
        
        #reassigns audio data with one collected, 
        #rame rate ensured to match with one previously chosen
        
        return_file.frame_rate = 22050
        #if the audio data has not been padded correctly, then it will be done so here 
        if len(return_file.audio_data) < 32768:
            return_file.audio_data = return_file.zero_padding_special(return_file.audio_data, 32768)


        #this is stored to prevent recalculations later, in the feedback section
        #calculates the STFT for processing
        self.temp_stft = return_file.stft(window_size = 32768, hopping_size = 8192)
        
        #loops through all istft results 
        for i in range(len(return_file.stft_result)):
            #creates instance of Network class to identify localised sounds
            network = Network(return_file.stft_result[i])
            #load the parameters and frequency association list 
            network.load_parameters_from_file("network_parameters2.npz")
            network.load_freq_association_list("freq_association_file.npz")

            #calculate the forward pass 
            result = network.forward()
            #calculate the type opf sound based off the location of the maximum result from the forward pass
            desired_sound_index = np.argmax(result)
            temp = self.daily_natural_sounds[desired_sound_index]
            #if sound identified in the list of selected sounds to be removed then it is remove
            if "🗸" in temp:
                
                data = return_file.stft_result[i]
                #update the stft once the appropriate frequencies have been removed
                #print("FFT data before:\n ", np.abs(return_file.stft_result[i]))
                return_file.stft_result[i] = return_file.remove_freqs(desired_sound_index, data, network.freq_association_list)
                #print("FFT data after:\n ", np.abs(return_file.stft_result[i]))
                
        #istft performed to obtain new audio data 
        return_file.istft(window_size = 32768, hopping_size = 8192)
        #audio data is updated with the istft results and normalised
        return_file.audio_data = return_file.istft_result / np.max(return_file.istft_result)



        
        











        




            

        #########################################

        def play_file():
            if np.size(return_file.audio_data) == 0:
                return
            else: 
                #plays the audio data 
                sd.play(return_file.audio_data, 22050)
                #waits until it has finished playing 
                sd.wait()

        #creates play button 
        play_button = tk.Button(
            text = "▶                 ", #signifying a play symbol
            width = 13,
            bd = 5,
            relief = "ridge",
            command = play_file) #calls the function play_file when button pressed 
        
        play_button.place(x = 70, y = 175) #placed in the middle, very large 
        play_button.configure(font = ("Aptos Bold", 20)) #makes text larger to display boldness 

        def download_audio_file():
            #saves file to personal files for later use 
            file_name = "output_audio1.wav"
            #converts float32 data type to int16
            audio_int16 = (return_file.audio_data * 32767).astype(np.int16)
            #opens the wav file as wf for writing in binary 
            with wave.open(file_name, "wb") as wf:
                #set the number of chanels as 1 (mono sound)
                wf.setnchannels(1)
                #set to 2 bytes (or 16 bits) per sample 
                wf.setsampwidth(2)
                #set the frame rate to match the frame rate recorded in  
                wf.setframerate(return_file.frame_rate)
                #converts numericl data into raw bit data 
                wf.writeframes(audio_int16.tobytes())

        #download audio file button created 
        download_audio = tk.Button(
            text = "Download Audio File ▼", #presented with a "download" like button 
            width = 20,
            bd = 5,
            relief = "ridge", #presents stability 
            bg = "#a6caec", #same colour as used in design section 
            command = download_audio_file) #calls the function to download the audio file when the button is pressed 
         
        download_audio.place(x = 101, y = 400)




























        #function for evaluating the feedback options 
        def feedback_modifications():
            #in case of errors occuring  
            try:
                #get variable's value 
                selected_feedback = selected_var2.get()

                #if the variable has this value, 
                if selected_feedback == "Not removed sound":
                    #destroys both the button and the option menu if it exists 
                    if self.give_feedback:
                        self.give_feedback.destroy()
                    if confirm_feedback:
                        confirm_feedback.destroy()

                    #takes the frequency association list and assigns it to scalar 
                    scalar = self.network.freq_association_list
                    print("Frequency association list before:\n ", scalar) 

                    #for all values where the frequency association lsit is less than 0.5, it doubles it
                    scalar[scalar < 0.5] = scalar[scalar < 0.5] * 2

                    print("Frequency association list after:\n ", scalar) 

                    #update the initialised version to make it global 
                    self.network.freq_association_list = scalar

                    #creates a label to return and try again with the updated frequency association list 
                    messaging = tk.Label(
                        text = "Click back and try again",
                        width  = 20,
                        height = 1,
                        bd = 5)
                    
                    #placed appropriately where the feedback section used to be 
                    messaging.place(x = 105, y = 280)


                #if the variable has this value, 
                if selected_feedback == "Too much sound removed":

                    #destroys both the button and the option menu if it exists 
                    if self.give_feedback:
                        self.give_feedback.destroy()
                    if confirm_feedback:
                        confirm_feedback.destroy()

                    #takes the frequency association list and assigns it to scalar
                    scalar = self.network.freq_association_list
                    print("Frequency association list before:\n ", scalar) 
                    
                    #for all values where the frequency association lsit is greater than 0.5, it divides it by 2 
                    scalar[scalar > 0.5] = scalar[scalar > 0.5] / 2

                    print("Frequency association list after:\n ", scalar)

                    #updates the initialised version to make it global 
                    self.network.freq_association_list = scalar

                    #creates a label to return and try again with the updated frequency association list
                    messaging = tk.Label(
                        text = "Click back and try again",
                        width  = 20,
                        height = 1,
                        bd = 5)
                    
                    #placed appropriately where the feedback section used to be
                    messaging.place(x = 105, y = 280)

                #if the variable has this value,     
                if selected_feedback == "Incorrect sound removed":
                    
                    #destroys both the button and the option menu if it exists 
                    if self.give_feedback:
                        self.give_feedback.destroy()
                    if confirm_feedback:
                        confirm_feedback.destroy()

                    #creates a similar function inside for identifying seconds where sound occurs 
                    def seconds_confirmation():
                       #in case of errors 
                       try:
                            #get the values of the selected_var3 and 4 variables 
                            selected_seconds = selected_var3.get()
                            selected_sound = selected_var4.get()

                            #obtain value of second selected 
                            x = seconds.index(selected_seconds)

                            #checks if previously selected or not 
                            if self.seconds[x][len(self.seconds[x]) - 1] == "🗸":
                                #update by truncating tick mark 
                                self.seconds[x] =  self.seconds[x][:len(self.seconds[x]) - 1]
                            else:
                                #adds the tick mark to present that second has been slected before 
                                self.seconds[x] = self.seconds[x] + "🗸"

                            #creates an empty list of data points, associated with the nth stft arrays 
                            data_points = []
                            
                            #finds stft subsections where sound occurs,
                            
                            #updates 4 times based off my hopping size
                            a = ((int(x) * 22050 / 32768) // 1 )
                            data_points.append(a)
                            data_points.append(a + 1)
                            data_points.append(a + 2)
                            data_points.append(a + 3)

                            #creates a numpy array of 25 zeros for desired output 
                            desired_output = np.zeros((4, 25))
                            #finds index of sound selected 
                            desired_index = self.daily_natural_sounds_copy.index(selected_sound)
                            #replaces this indexed point with a value of 1 for training 
                            desired_output[0][desired_index] = 1
                            desired_output[1][desired_index] = 1
                            desired_output[2][desired_index] = 1
                            desired_output[3][desired_index] = 1
                            
                            #temporary stft result collection 
                            training_stft = []

                            #creates a counter
                            j = int(data_points[0])

                            #only works in the range of the data points 
                            while j < len(data_points):
                                #in case out of range 
                                try:
                                    #assign the appropriate stft values 
                                    y = return_file.stft_result[int(data_points[j])]
                                    #appends to the temporary stft result 
                                    training_stft.append(y)
                                    #increment j 
                                    j += 1
                                except:
                                    #increment j 
                                    j += 1

                            #ensures they a re of the same length 
                            desired_output = desired_output[:len(training_stft)] 

                            #train the data with the desire output, and the training data as "training_stft"
                            #learning rate = 0.01 and epoch = 1
                            self.network.train(training_stft, desired_output, 0.01, 1)
                            #reset varaibles to what they were initially 
                            selected_var3.set("Second at which sound occurs: ")
                            selected_var4.set("Sound which occurs: ")

                            #if it exists, it destorys the widgets associated 
                            if self.time_locations:
                                self.time_locations.destroy()
                            if self.sound_occ:
                                self.sound_occ.destroy() 

                            #recreates the widget for seconds 
                            self.time_locations = tk.OptionMenu(
                                self.window,
                                selected_var3, #appropriate variable foor seconds
                                *self.seconds) # splits list of total seconds from seconds list 

                            #placed appropriately 
                            self.time_locations.place(x = 70, y = 250)

                            #recreates the widget for the sound slected 
                            self.sound_occ = tk.OptionMenu(
                                self.window,
                                selected_var4, #appropriate variable for sound
                                *self.daily_natural_sounds_copy)#splits list of sounds (copy version) 

                            #placed appropriately 
                            self.sound_occ.place(x = 70, y = 300)
                    
                            #recreates confirmation button for both sounds and seconds 
                            confirm_both = tk.Button(
                                text = "Confirm choices", #text to confirm choices 
                                width = 20,
                                bd = 5,
                                command = seconds_confirmation) #self referential to the function it is ingrained in 

                            #placed in the same place as before 
                            confirm_both.place(x = 101, y = 350)
                            return
                            
                       except: 
                            return #if no variable 



                        

                    #creates seconds list 
                    seconds = [] 

                    #loops through number of seconds, obtained from dividing by the number of data points by the frame rate 
                    for i in range((len(self.audio_data) // 22050)):
                        #add the seconds in string form 
                        seconds.append(str(i))
                    #updates the oiginal initilisation with this list  
                    self.seconds = seconds
                    
                    #creates a variable in Tkinter for seconds 
                    selected_var3 = tk.StringVar()
                    #set to appear as a display for selecting seconds  
                    selected_var3.set("Second at which sound occurs: ")

                    #creates a variable in Tkinter for sounds
                    selected_var4 = tk.StringVar()
                    #set to appear as a display for selecting sounds
                    selected_var4.set("Sound which occurs: ")

                    #create an option menu for time, replacing the initialised version of this widget 
                    self.time_locations = tk.OptionMenu(
                        self.window,
                        selected_var3, # appropriate variable for time 
                        *self.seconds) #splits seconds list for slection process 
                    
                    #placed appropriately 
                    self.time_locations.place(x = 70, y = 250)

                    #create an option menu for sounds, replacing the initialised version of this widget 
                    self.sound_occ = tk.OptionMenu(
                        self.window,
                        selected_var4, #appropriate variable for sounds 
                        *self.daily_natural_sounds_copy) #splits the daily natural sound list
                                                         #(copy version) for selection 
                    #placed appropriately 
                    self.sound_occ.place(x = 70, y = 300)
                    
                    #creates a confirmation button once both time and sound have been slected
                    
                    confirm_both = tk.Button(
                        text = "Confirm choices", #chosen display text 
                        width = 20,
                        bd = 5,
                        command = seconds_confirmation) #command is referencing a function for training the network based on the time and sounds 
                    #placed appropriately below these other drop-down menus 
                    confirm_both.place(x = 101, y = 350)  
            except:
                return #in case of errors, or no variables 



            

     
            
        #creates a list of three options
        feedback_option = ["Not removed sound",
                           "Too much sound removed",
                           "Incorrect sound removed"] 

        #creates a selected variable
        selected_var2 = tk.StringVar()
        #set as appropriate display title
        selected_var2.set("Provide Feedback: ") 
        self.give_feedback = tk.OptionMenu(self.window, #self.window initialised originally 
                                      selected_var2, #variable which will be assigned 
                                      *feedback_option) #splits list into options being slected from 

        #placed in around the centre 
        self.give_feedback.place(x = 110, y = 250)

        #creates confirmation button 
        confirm_feedback = tk.Button(
            text = "Confirm Feedback", # text displayed 
            width = 20,
            bd = 5,
            command = feedback_modifications) #command is the function to evaluate the feedback 

        #placed in the centre and just below the feedback selection 
        confirm_feedback.place(x = 101, y = 300)

        
































        
        

        def download_video_file():
            
            return
        
        download_video = tk.Button(
            text = "Download Video File ▼",
            width = 20,
            bd = 5,
            relief = "ridge",
            bg = "#a6caec",
            command = download_video_file)
         
        #download_video.place(x = 101, y = 430)
        
            

        #########################################

        
        #back button created 
        back_button = tk.Button(
            text = "Back",
            fg = "black",
            bg = "#ff0000", #same red used as in design section 
            width = 12,
            height = 2,
            command = self.file_display_menu) #returns the title display screen
                                              #shown when pressed
        #placed at the same height as the continue button but to the left 
        back_button.place(x = 10, y = 500)

        #home button created 
        home_button = tk.Button(
            text = "Home",
            fg = "black",
            bg = "#8ed973",#same shade of green chosen in design section
            width = 12,
            height = 2,
            command = self.display_menu) #the display screen shown when pressed  
        
        #place the continue button in the same place as the title display screen 
        home_button.place(x = 250, y = 500)
















































        

class AudioProcessor:
    def __init__(self, file_name, audio_data):
        #self.file_name initialised as file_name from passed parameter 
        self.file_name = file_name
        #self.audio_data and self.frame_rate are initialised using the self.load_audio function
        if file_name != None: 
            self.audio_data, self.frame_rate = self.load_audio(file_name, 22050)
        else:
            self.audio_data, self.frame_rate = audio_data, 22050 
        #self.fourier_functions are initialised None for future calculations 
        self.fft_result = None
        self.stft_result = None
        self.ifft_result = None
        self.istft_result = None
        #if the padded_audio_data is accidentally called
        self.padded_audio_data = self.audio_data
        #other initialisations used later to allow for easy replacement 
        self.cleaned_audio = None
        self.is_compressed = None
        self.window_array = []
        self.freqs = None
        self.modded_fft = None
        
        
    def load_audio(self, file_name, target_fr = 22050):
        #retreieves audio data and the frame rate
        audio_data, frame_rate = librosa.load(file_name, sr = None)
        if frame_rate != target_fr:
            #resamples the audio such that it has a constant frame rate
            #this, alongside a later function ensures consistent frequency bins
            audio_data = librosa.resample(audio_data,orig_sr = frame_rate, target_sr = target_fr)
        #returns the audio data and the target frame rate
        return audio_data, target_fr

    def play_audio(self, data):
        #data is converted to a numpy array, numpy imported as np
        data = np.asarray(data)
        if np.iscomplexobj(data):
            #uses only the real parts of the data
            data = np.real(data)
        #normalises the data
        data = data / np.max(np.abs(data))
        #plays the audio using sounddevice which was imported as sd
        sd.play(data, self.frame_rate)
        sd.wait()

    #Defining the Fast Fourier Transform

    def fft(self, audio_data):
        #find length of audio sample, function defined later to ensure a power of 2
        N = len(audio_data)
    
        if N <= 1:
            return audio_data #base case, returning the audio data by itself
    
        even_data, odd_data = [], [] #creating an even and odd index
    
        for i in range(N//2):
            even_data.append(audio_data[2*i]) #add to even index
            odd_data.append(audio_data[2*i +1]) #add to odd index

        freq_even = self.fft(even_data) #recursive call to perform the fft on only the even indexes 
        freq_odd = self.fft(odd_data) #recursive call to perform the fft on only the odd indexes

        T = []
    
        for k in range(N//2):
            #"twiddle" factors are the complex exponential term before each part of the odd index 
            twiddle = cmath.exp(-2j * cmath.pi * k / N) * freq_odd[k]
            T.append(twiddle)

        combined = []

        for k in range(N//2):
            #adding the values to the list together
            combined.append(freq_even[k] + T[k])
        for k in range(N//2):
            #changes to a minus T[k] here because of the nature of complex exponentials
            #providing the conjugate to the first N//2 values 
            combined.append(freq_even[k] - T[k])
        # returns the combined result

        return combined

    #Defining the Inverse Fast Fourier Transform

    def ifft(self, freq_data):
        #find length of audio sample, function defined later to ensure a power of 2 
        N = len(freq_data)
    
        if N <= 1:
            return freq_data #base case, returning the frequency data by itself 
    
        even_data, odd_data = [], [] #creating an even and odd index 
    
        for i in range(N//2):
            even_data.append(freq_data[2*i]) #add to even index 
            odd_data.append(freq_data[2*i +1]) #add to odd index 

        audio_even = self.ifft(even_data) #recursive call to perform the ifft on only the even indexes 
        audio_odd = self.ifft(odd_data) #recursive call to perform the ifft on only the odd indexes 

        T = []
    
        for k in range(N//2):
            #"twiddle" factors are the complex exponential term before each part of the odd index 
            twiddle = cmath.exp(2j * cmath.pi * k / N) * audio_odd[k]
            T.append(twiddle)

        combined = []

        for k in range(N//2):
            #adding the values to the list together
            combined.append(audio_even[k] + T[k])
        for k in range(N//2):
            #changes to a minus T[k] here because of the nature of complex exponentials
            #providing the conjugate to the first N//2 values 
            combined.append(audio_even[k] - T[k])


        #only normalises at the very end of the process, rather than continuously throughout-
            #which makes the values otherwise exponentially small  
        if N == 32768 or self.window_size != None:
            #returns every element scaled by the length, up to the original length of the data 
            return [x / N for x in combined][:len(self.audio_data)]
        else:
            #otherwise return the result 
            return combined
        

            
        

    #Defining zero padding the data

    def zero_padding_special(self, audio_data, target_size):
        #flattens if multidimensional 
        audio_data = np.asarray(audio_data).flatten() 
        #calculates the length of the audio data
        
        N = len(audio_data)
        
        if N < target_size: #ensures of correct size initially
            #uses numpy to "pad" with zero-values until it has reached the next power of 2
            audio_data = np.pad(audio_data, (0, 32768 - N), 'constant')
            return audio_data #doesn't need padding
        
        if N!= target_size and N > target_size:
            def next_power_of_2(x):
                if x == 0:
                    return 1
                return 2**(x - 1).bit_length()
            
            next_pow_2 = next_power_of_2(N)
            #uses numpy to "pad" with zero-values until it has reached the next power of 2
            audio_data = np.pad(audio_data, (0, next_pow_2 - N), 'constant')
            return audio_data 
        
        
    
    

        
    
    def reduce_data_samples(self, target_size):
        #finds size of the padded audio data
        #which is by default the size of the audio data 
        size = len(self.padded_audio_data)
        if size < target_size:
            #uses padding function to create enough data for the target size
            self.zero_padding_special(self.audio_data, target_size)

        #finds the whole number "jumps, which is just 1 if the target size and size are the same   
        size = len(self.padded_audio_data)
        increment = size // target_size
        #creates a temporary modded_fft list
        modded_fft = []
    
        
        if size > target_size:
            #target size number of values 
            for i in range(target_size):
                sum = 0
                for j in range(increment):
                    #sums all the values within the increment 
                    sum += self.fft_result[i*increment + j]
                #appends the average value of this increment
                modded_fft.append(sum/ increment)
            self.modded_fft = modded_fft
            self.freqs = self.freqs[:target_size] * increment 
            
        else:
            self.modded_fft = self.fft_result
        
        self.modded_fft = self.fft_result
        return

    #Defining the Frequency Bins of the audio


    def calc_freq_bins(self, frame_rate, target_size = 32768):

        N = target_size #target_size used as we expect a constant input size
        
        freq_bins = [] #define an empty list

        for k in range(N//2): #for positive frequencies
            f = k*frame_rate/N #calculates from formula for the kth frequency bin
            freq_bins.append(f) #adds to the freq_bin list
        
        for k in range(N//2, N): #for negative frequencies
            f = (k-N)*frame_rate / N #calculates from formula for the (N-k)th frequency bin
            freq_bins.append(f) #adds to the freq_bin list 

        self.freqs = freq_bins

        return freq_bins #returns the freq_bins for use within the process_audio function

    def process_audio(self, target_size):
        self.padded_audio_data = self.zero_padding_special(self.audio_data, target_size)
        #print(len(self.padded_audio_data))
        self.fft_result = np.array(self.fft(self.padded_audio_data))
        self.freqs = self.calc_freq_bins(self.frame_rate, target_size)
        #self.plot_spectrum(self.fft_result)
        self.reduce_data_samples(target_size)
        #print(self.modded_fft- self.fft_result) 
        #print(len(self.modded_fft))
        #self.plot_spectrum(self.modded_fft)
        
        ##################################################################
        
        #self.modded_fft = np.abs(self.modded_fft) / np.max(self.modded_fft)

        ##################################################################

        

    def window_function(self, window_size):
        #assign the window size to be N
        N = window_size
        #creates a list for all the values of the hann window
        windowing = [] 

        for i in range(N):
            #append each value to the list 
            windowing.append(0.5* (1 - np.cos(2* np.pi * i / N)))

        #replace self.window_array with your calculated windowing list as a numpy array 
        self.window_array = np.array(windowing)
        

    def sum_total_window(self, window_size): 
        #assign the window size to be N 
        N = window_size
        #set sum to be zero
        sum = 0
        #loop through all the values within the hann window
        for i in range(N):
            #print(i)
            #add the value of the window array at point i 
            sum += self.window_array[i] 
        #returns sum of the window function values 
        return sum 
        

    def segment_lists(self, window_size, hopping_size):
        #self.zero_padding_special(self.audio_data, window_size)
        #calculates the number of segments that can be created from audio data
        num_segments = int((len(self.audio_data) - window_size) // hopping_size) + 1
        #creates empty list of segmented data 
        segments = []

        #loops through the number of segments available 
        for i in range(num_segments):
            #finds starting indice for ith segment 
            start = i * hopping_size
            #finds ending indice for ith segment 
            end = start + window_size
            #appends all values to segements 
            #starting from the starting indice and ending at the ending indice 
            segments.append(self.audio_data[start:end])
        #returns the segments list to the user 
        return segments

    def stft(self, window_size, hopping_size):
        #segments the signal using the segment_signal function 
        segments = self.segment_lists(window_size, hopping_size)
        #calculates the number of segments that can be created from the audio data 
        num_segments = (len(self.audio_data) - window_size) // hopping_size + 1
        #creates an empty list of the stft results 
        stft_result = []
        
        #call window function 
        self.window_function(window_size)
        
        #loops through all the segments 
        for k in range(num_segments):
            #multiply the window function by the current segment  
            segment = segments[k] * np.array(self.window_array)
            #perform the fft on the windowed segment and append it tho the stft results 
            stft_result.append(self.fft(segment))

        #assigns self.stft_reults to the numpy array converted stft_result 
        self.stft_result = np.array(stft_result)
        #returns the result of the stft transform the the user 
        return self.stft_result 


    def istft(self, window_size, hopping_size):
        #calculates the number of segments using the pre-calculated stft results 
        num_segments = len(self.stft_result)
        #calculates the number of samples in the audio data 
        num_samples = (num_segments - 1) * hopping_size + window_size
        #creates a list of zeroes as the istft result 
        istft_results = np.zeros(num_samples)
        #calculate sum of the window function values 
        sum_window = self.sum_total_window(window_size)
        
        #loops through each segment 
        for m in range(num_segments):
            #finds starting indice for mth indice
            start = m * hopping_size
            #finds ending indice for mth indice 
            end = start + window_size
            #adds the ifft results of the current segment to the istft results list 
            istft_results[start:end] += np.real(self.ifft(self.stft_result[m], window_size))
        #normalises the reconstructed signal by dividing by the sum of the window function values 
        self.istft_result = istft_results / sum_window
        #returns the reconstructed audio data 
        return self.istft_result






    #defining the basic filters 

    def apply_filter(self, fft_result):

        #calculate frequencies just in case 
        self.freqs = self.calc_freq_bins(22050, 32768)
        #calculates maximum magnitude 
        max_mag = np.max(fft_result)
        #creates a low and high threshold 
        threshold_freq_low = 0
        threshold_freq_high = 20000
        #used to create a magnitude threshold 
        magnitude_threshold = 0.0001 *max_mag

        #assigns freqs to the magnitude of the frequencies 
        freqs = np.abs(self.freqs)
        mag_fft = np.abs(fft_result)

        #loops through all the frequencies 
        for i in range(len(freqs)):
            #assigns a certain magnitude from the fft result 
            #calculates frequency at specific point
            freq = freqs[i]
            #if the frequency isn't within the range then it is set to 0
            if (threshold_freq_low > freq or freq > threshold_freq_high):
                fft_result[i] = 0
            #if the magnitude isn't within the magnitude range then it is set to 0
            if  mag_fft[i] <= magnitude_threshold:
                fft_result[i] = 0
        #returns result 
        return fft_result 

    #create function to remove frequencies 
    def remove_freqs(self, desired_sound_index, fft_result, freq_association_list):
        #creates a list of scalars based on the section of desired sounds 
        scalar = freq_association_list[desired_sound_index]
        #scales scalars between 0 and 1 
        scalar = scalar / np.max(scalar)
        #fft_result = np.abs(fft_result)
        #reduces the frequencies at each value by a certain amount 
        fft_result -= scalar * fft_result 
        #returns result 
        return fft_result 



        


    #defining our plotting function

    def plot_spectrum(self, fft_result):
        #doesn't plot without fft data 
        if self.fft_result is None:
            #audio processed
            self.process_audio()

        #convert to numpy array
        self.fft_result = np.array(fft_result)
        #get total number of samples in padded audio data
        N = self.padded_audio_data.shape[-1]

        #check if the fft result contains multiple (frames or windows)/ dimensions
        if fft_result.ndim > 1:
            magnitude = np.abs(fft_result)
            phase = np.angle(fft_result).mean(axis = 0)
            real_part = np.real(fft_result).mean(axis = 0)
            imaginary_part = np.imag(fft_result).mean(axis = 0)
        else:
            magnitude = np.abs(fft_result)
            phase = np.angle(fft_result)
            real_part = np.real(fft_result)
            imaginary_part = np.imag(fft_result)
        
        plt.figure(figsize=(12, 10))

        #Magnitude spectrum
        plt.subplot(4, 1, 1)
        plt.plot(self.freqs[:N // 2], magnitude[:N // 2])  #stay positive
        plt.title('Magnitude Spectrum')
        plt.xlabel('Frequency (Hz)')
        plt.ylabel('Magnitude')
        plt.grid(True)

        #Phase spectrum

        plt.subplot(4, 1, 2)
        plt.plot(self.freqs[:N // 2], phase[:N // 2], color = "orange")  #POSITIVE, I SAY
        plt.title('Phase Spectrum')
        plt.xlabel('Frequency (Hz)')
        plt.ylabel('Phase (radians)')
        plt.grid(True)

        #Real part
        plt.subplot(4, 1, 3)
        plt.plot(self.freqs[:N // 2], real_part[:N // 2], color = "red")  #DID YOU HEAR ME?? MFING POSITIVE
        plt.title('Real Part of FFT')
        plt.xlabel('Frequency (Hz)')
        plt.ylabel('Real')
        plt.grid(True)

        #Imaginary part
        plt.subplot(4, 1, 4)
        plt.plot(self.freqs[:N // 2], imaginary_part[:N // 2], color = "purple") #yeah yeah, positive frequencies and what not
        plt.title('Imaginary Part of FFT')
        plt.xlabel('Frequency (Hz)')
        plt.ylabel('Imaginary')
        plt.grid(True)

        plt.tight_layout()
        plt.show()

    
#Running the program





































class Network:
    #weight_matrix and bias_matrix initialised as none for when it hasn't had training data before 
    def __init__(self, training_data, weight_matrix = None, bias_matrix = None):
        
        magnitude_spectrum = np.abs(training_data) # finds the absolute value of the fft data 
        max_mag = np.max(magnitude_spectrum)#uses a numpy function to find the maximum magnitude 
        self.input_layer = (magnitude_spectrum) / (max_mag) #normalises the data such that it is between 0 and 1 

        self.input_size = 32768 #fixed size input 
        self.layer_1_size = 2048 #chosen as 8 times smaller than input layer 
        self.layer_2_size =  1024 #chosen as 2 times smaller than first hidden layer 
        self.layer_3_size = 256  # chosen as 4 times smaller than second hidden layer 
        self.layer_4_size = 128  # chosen as 2 times smaller than third hidden layer
        self.layer_5_size = 32  # chosen as 4 times smaller than fourth hidden layer 
        self.output_size = 25 # chosen as there are 25 categories of sound that I have picked 

        self.cost_tot = 0 # initialises the total number of "cost" to be zero 
        self.num_test = 0 # initialises the number of tests to be zero 
        self.costs = [] #stores the result of the cost function over time 

        self.d1 = None
        self.d0 = None # inititialised as None 

        ###################################
        self.freq_association_list = np.zeros((25, 32768), dtype = 'float64') # initialised as 25*32768 numpy array for later replacement 
        ###################################
        
        # Initialize weights with He initialization
        if weight_matrix is None:
            #each weight matrix is defined to have self.layer_n size rows and self.layer_n-1 size columns
            #each value in this matrix is defined to be a random number from the standard deviation that is appropriately sized 
            self.weights_1 = np.random.randn(self.layer_1_size, self.input_size) * np.sqrt(2.0 / self.input_size)
            self.weights_2 = np.random.randn(self.layer_2_size, self.layer_1_size) * np.sqrt(2.0 / self.layer_1_size)
            self.weights_3 = np.random.randn(self.layer_3_size, self.layer_2_size) * np.sqrt(2.0 / self.layer_2_size)
            self.weights_4 = np.random.randn(self.layer_4_size, self.layer_3_size) * np.sqrt(2.0 / self.layer_3_size)
            self.weights_5 = np.random.randn(self.layer_5_size, self.layer_4_size) * np.sqrt(2.0 / self.layer_4_size)
            self.weights_6 = np.random.randn(self.output_size, self.layer_5_size) * np.sqrt(2.0 / self.layer_5_size)
            
        else:
            #if the weight matrix has already been provided, it is initialised as these values 
            self.weights_1 = weight_matrix[0]
            self.weights_2 = weight_matrix[1]
            self.weights_3 = weight_matrix[2]
            self.weights_4 = weight_matrix[3]
            self.weights_5 = weight_matrix[4]
            self.weights_6 = weight_matrix[5]

        if bias_matrix is None:
            #each bias is defined to be the layer_n size with zeroes, such that there are no biases to new data
            self.bias_1 = np.zeros(self.layer_1_size)
            self.bias_2 = np.zeros(self.layer_2_size)
            self.bias_3 = np.zeros(self.layer_3_size)
            self.bias_4 = np.zeros(self.layer_4_size)
            self.bias_5 = np.zeros(self.layer_5_size)
            self.bias_6 = np.zeros(self.output_size)
        else:
            #if the bias matrix has already been provided, itis initialised as these values 
            self.bias_1 = bias_matrix[0]
            self.bias_2 = bias_matrix[1]
            self.bias_3 = bias_matrix[2]
            self.bias_4 = bias_matrix[3]
            self.bias_5 = bias_matrix[4]
            self.bias_6 = bias_matrix[5]

    def relu(self, x):
        #very simple activation function that returns 0 if x < 0 and otherwise x
        return np.maximum(0, x)

    def relu_derivative(self, x):
        #the derivative is 1 for x > 0 and otherwise 0
        return np.where(x > 0, 1, 0)

    def sigmoid(self, x):
        #sigmoid function calculation which avoids overflow/ underflow
        #errors by "clipping" off values greater than 100 or less than -100 
        x = np.clip(x, -100, 100)
        return 1 / (1 + np.exp(-x))

    def softmax(self, x):
        #shift x by the max value to stabilise the calculation
        shift = x - np.max(x)
        #clip values in shift to avoid overflow/underflow errors 
        shift = np.clip(shift, -500, 500)
        exps = np.exp(shift)
        #returns softmax calculation 
        return exps / np.sum(exps)

    def clip_gradients(self, gradients, threshold = 1.0):
        #ensures gradient values o not get exponentially large/ small 
        return np.clip(gradients, -threshold, threshold)

    def forward(self):
        #creates linear combination of the first layer of weights, with an added bias 
        self.z1 = np.dot(self.weights_1, self.input_layer) + self.bias_1
        #activation function
        self.a1 = self.relu(self.z1)
        
        #creates linear combination of the second layer of weights, with an added bias
        self.z2 = np.dot(self.weights_2, self.a1) + self.bias_2
        #activation function
        self.a2 = self.relu(self.z2)

        #creates linear combination of the third layer of weights, with an added bias
        self.z3 = np.dot(self.weights_3, self.a2) + self.bias_3
        #activation function
        self.a3 = self.relu(self.z3)

        #creates linear combination of the fourth layer of weights, with an added bias
        self.z4 = np.dot(self.weights_4, self.a3) + self.bias_4
        #activation function
        self.a4 = self.relu(self.z4)

        #creates linear combination of the fifth layer of weights, with an added bias
        self.z5 = np.dot(self.weights_5, self.a4) + self.bias_5
        #activation function
        self.a5 = self.relu(self.z5)

        #creates linear combination of the sixth layer of weights, with an added bias
        self.z6 = np.dot(self.weights_6, self.a5) + self.bias_6
        #"squishes" all values between 0 and 1
        self.a6 = self.softmax(self.z6)
        
        #returns the final layer, the expected outpouts 
        return self.a6

    def costing(self, training_data, desired_output):
        # using cross entropy loss instead of a traditional mean-square-error
        cost = self.cross_entropy_loss(desired_output)
        #update cost_tot
        self.cost_tot += cost
        #update number of tests 
        self.num_test += 1
        #update cost function 
        self.cost_func = self.cost_tot / self.num_test
        #returns current cost function 
        return self.cost_func
    
    def cross_entropy_loss(self, desired_output):
        #1e-9 used to ensure that it is never 0, where it is undefined
        #sum over all of the desired outputs using the formula provided
        #divide by the number of values to find an average 
        return -np.sum(desired_output * np.log(self.a6 + 1e-9)) / len(desired_output)

    def normalise_data(self, data):
        magnitude_spectrum = np.abs(data) # finds the absolute value of the fft data 
        max_mag = np.max(magnitude_spectrum)#uses a numpy function to find the maximum magnitude 
        return magnitude_spectrum / max_mag #normalises the data such that it is between 0 and 1 

    def backpropagation(self, training_data, desired_output, learning_rate):
        #ensure the input layer is updated if in training 
        self.input_layer = training_data
        # calculates the output of the inputs 
        self.forward()

        #calculate the difference between output and desired output 
        d6 = self.a6 - desired_output

        #using chain rule to determine the gradients of each layer 
        d5 = np.dot(self.weights_6.T, d6) * self.relu_derivative(self.z5)
        d4 = np.dot(self.weights_5.T, d5) * self.relu_derivative(self.z4)
        d3 = np.dot(self.weights_4.T, d4) * self.relu_derivative(self.z3)
        d2 = np.dot(self.weights_3.T, d3) * self.relu_derivative(self.z2)
        d1 = np.dot(self.weights_2.T, d2) * self.relu_derivative(self.z1)
        #repeat chain rule process using the ReLu derivative of the input layer 
        d0 = np.dot(self.weights_1.T, d1) * self.relu_derivative(self.input_layer) 
        
        self.d1 = d1
        self.d0 = d0
        print("d0", d0)
        # update the weights using gradient descent and a learning rate
        #regular parameter used to prevent overfitting by penalising large weights 
        reg_param = 0.01
        self.weights_6 -= learning_rate * (np.outer(d6, self.a5) + reg_param * self.weights_6)
        self.weights_5 -= learning_rate * (np.outer(d5, self.a4) + reg_param * self.weights_5)
        self.weights_4 -= learning_rate * (np.outer(d4, self.a3) + reg_param * self.weights_4)
        self.weights_3 -= learning_rate * (np.outer(d3, self.a2) + reg_param * self.weights_3)
        self.weights_2 -= learning_rate * (np.outer(d2, self.a1) + reg_param * self.weights_2)
        self.weights_1 -= learning_rate * (np.outer(d1, self.input_layer) + reg_param * self.weights_1)

        #update the biases 
        self.bias_6 -= learning_rate * d6
        self.bias_5 -= learning_rate * d5
        self.bias_4 -= learning_rate * d4
        self.bias_3 -= learning_rate * d3
        self.bias_2 -= learning_rate * d2
        self.bias_1 -= learning_rate * d1
        
    #used to prevent the network from overfitting difference 
    def shuffling(self, training_data, desired_output):
        #shuffles the training data and their relevant desired output
        combined = list(zip(training_data, desired_output))
        #randomly shuffles them to prevent overfitting 
        random.shuffle(combined)
        #assigns the shuffled data respectively 
        shuffled_training_data, shuffled_desired_output = zip(*combined)
        #converts into numpy arrays for ease with the training process 
        shuffled_training_data = np.array(shuffled_training_data)
        shuffled_desired_output = np.array(shuffled_desired_output)
        
        
        #returns both shuffled data selections 
        return shuffled_training_data, shuffled_desired_output

    def train(self, training_data, desired_output, learning_rate, num_epochs):
        #ensures they a re of the same length 
        desired_output = desired_output[:len(training_data)] 
        
        # loops num_epochs times to test the training data respectively 
        for epoch in range(num_epochs):
            #initialised for testing processes
            self.cost_tot = 0
            self.num_test = 0
            #shuffle training data and desired output
            if len(training_data) > 1:
                training_data, desired_output = self.shuffling(training_data, desired_output)
           
            #loops through the training data
            for k in range(len(training_data)):
                #normalise the data being inputted 
                normalised_input = self.normalise_data(training_data[k])
                #changed within class for ease of calculations 
                self.input_layer = normalised_input
                #print(len(self.input_layer)) 
                
                #perform forward pass on the data
                predictions = self.forward()
                
                #used for testing purposes 
                print("Epoch", epoch + 1, "Sample", k)
                print("Predictions:", np.round(predictions, 8))
                print("Desired Output:", desired_output[k])
                
                #calculates the cost of the function using the inputted desired output, on the training data

                #cost = self.costing(training_data[k], desired_output[k])
                
                #updates cost function

                #self.costs.append(cost)

                #perform backward pass, updating weights and biases for the example training data
                #exponentially decreasing learning rate such that the data is not overfit 
                
                self.backpropagation(normalised_input, desired_output[k], learning_rate = learning_rate*(0.95**epoch))

                predictions = self.forward()
                
                #used for testing purposes 
               # print("Epoch", epoch + 1, "Sample", k)
                print("New predictions:", np.round(predictions, 8)) 
                #print("Desired Output:", desired_output[k])
                
                ################################ 
                self.freq_importance() #called to update the "self.freq_association_list" array 
                ################################
                
            # print cost every epoch 20 epochs 
            if (epoch + 1) % 1 == 0:
                #print("Epoch:", epoch + 1, "Cost:", cost)
                
                #uses plot cost function to display the cost function over time 

                #self.plot_costs()
                
                #saves the updated parameters and frequency importance every epoch to save computation 
                self.save_parameters_to_file()
                self.save_freq_association_list() 

                
    def plot_costs(self):
        #uses matplotlib to plot 
        plt.plot(self.costs)
        #x-axis label
        plt.xlabel('Epoch')
        #y-axis label 
        plt.ylabel('Cost')
        plt.title('Cost Function Over Epochs')
        #displays screen 
        plt.show()
        
    def save_freq_association_list(self):
        #uses numpy function np.savez to save parameters to a npz file
        np.savez("freq_association_file.npz",
                 freq_association_list = self.freq_association_list)

    def load_freq_association_list(self, file_name):
        #uses numpy function np.load to load the parameters from the npz file for use 
        data = np.load(file_name)
        self.freq_association_list = data['freq_association_list'] 
    

    def save_parameters_to_file(self):
        #uses numpy function np.savez to save parameters to a npz file 
        np.savez("network_parameters.npz", # file name chosen 
                 weights_1 = self.weights_1,
                 weights_2 = self.weights_2,
                 weights_3 = self.weights_3,
                 weights_4 = self.weights_4,
                 weights_5 = self.weights_5,
                 weights_6 = self.weights_6,
                 bias_1 = self.bias_1,
                 bias_2 = self.bias_2,
                 bias_3 = self.bias_3,
                 bias_4 = self.bias_4,
                 bias_5 = self.bias_5,
                 bias_6 = self.bias_6)

    def load_parameters_from_file(self, file_name):
        #uses numpy function np.load to load the parameters from the npz file for use
        data = np.load(file_name)
        #alternative names could be used if the file has been renamed 
        self.weights_1 = data['weights_1']
        self.weights_2 = data['weights_2']
        self.weights_3 = data['weights_3']
        self.weights_4 = data['weights_4']
        self.weights_5 = data['weights_5']
        self.weights_6 = data['weights_6']
        self.bias_1 = data['bias_1']
        self.bias_2 = data['bias_2']
        self.bias_3 = data['bias_3']
        self.bias_4 = data['bias_4']
        self.bias_5 = data['bias_5']
        self.bias_6 = data['bias_6']


    def freq_importance(self):
        #assigns magnnitude of self.d0
        freq_importance = np.abs(self.d0)
        #loops through all 25 categories 
        for i in range(25):
            #finds relative relation of frequencies with certain inputs 
            self.freq_association_list[i] += freq_importance[i] * self.input_layer 
            ####when called, use: self.freq_association / np.sum(self.freq_association)
            
    #function created for a SHAP approximation of each of the network 
    #helps to understand which inputs have the most drastic effect on specific outputs 

    def SHAP_approx(self, iteration, class_num):
        #SHAP vector created to assign importance to each vector 
        SHAP_matrix = np.zeros((25, self.network.input_size)) 
    
        for loop in range(25):
            SHAP_matrix.append([])
        #calculates network size 
        M = self.network.input_size
        #inputs assigned 
        list_inputs = self.input_layer
        normal = (np.mean(list_inputs)) #normalised inputs 
        SHAP_x = (list_inputs - normal ) * self.d1 #SHAP values calculated
        SHAP_matrix[class_num] += SHAP_matrix[class_num] #SHAP matrix formed 

'''

audio = AudioProcessor("output_audio1.wav", None)


sd.play(audio.audio_data, 22050)
#waits until it has finished playing 
sd.wait()

audio.process_audio(32768) 
fft_result = np.abs(audio.modded_fft)
x = audio.ifft(audio.modded_fft)
new_audio_data = np.real(x)
new_audio_data /= np.max(new_audio_data)
print(np.max(new_audio_data))
print(np.max(audio.audio_data))
print("what2")
sd.play(new_audio_data, 22050)
#waits until it has finished playing 
sd.wait()'''


#creates class app   
app = App()
#display starting menu 
app.display_menu()

