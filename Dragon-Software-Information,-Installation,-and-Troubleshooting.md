# State of Current Software

#### Software Version

Currently we are using v13.00.000.071 on a Windows 10 machine, v10.0.14393 in our testing environment

#### Browser Compatibility
- **IE:** Dragon dictation should **work natively** with internet explorer to input text into our editor. To navigate the web using browser elements, you may need to download an extension, which can be found [here](https://www.nuance.com/products/help/dragon/dragon-for-pc/enx/professionalgroup/main/Content/Web/installing_and_enabling_the_dragon_web_extension.htm). Currently we do not use an IE extension, but users who find themselves using one should let us know what desired behavior necessitated the installation, and what version of the extension they've installed. 
- **Chrome:** Dragon requires a chrome extension in order to work effectively, which can be found [here](https://www.nuance.com/products/help/dragon/dragon-for-pc/enx/professionalgroup/main/Content/Web/installing_and_enabling_the_dragon_web_extension.htm?Highlight=installing%20chrome%20extension). Currently, we use **v15.0.0.58** of this extension, and have had issues with other versions. To learn more, see the section below labeled "Problem: Extension incompatibility"

These are the only two browsers we have done considerable testing on. Users who find themselves using browsers not listed here should let us know if they run into any issues by lodging an issue on our [GitHub page here](https://github.com/standardhealth/flux/issues). 


# Common Issues and Solutions: 

## Problem: Dragon doesn't understand me too well
Some users (the devs included) have had issues with Dragon not understanding them particularly well, especially when using domain-specific language (e.g. referring to specific names of drugs or clinical trials). The solution we've had success with is creating a user profile, going through the training involved in the setup of that profile, feeding Dragon domain-specific files on which it can train itself to recognize new terms in bulk, and training dragon in particular on some tricky words.

### Solution: Creating and training your user profile accordingly
- *To create a profile*: Follow the guide laid out on Dragon's website [here](https://www.nuance.com/products/help/dragon/dragon-for-pc/enx/professionalgroup/main/Content/Users/working_with_user_profiles.htm). 
- *To teach dragon terms using text-based files*: Follow the guide laid out on Dragon's website [here] (https://www.nuance.com/products/help/dragon/dragon-for-pc/enx/professionalgroup/main/Content/Vocabulary/adding_words_to_your_vocabulary.htm?Highlight=vocabulary%20document), specifically under the section titled "Adding words and phrases from specific documents". 
- *To teach dragon specific terms*: Follow the guide laid out on Dragon's website [here] (https://www.nuance.com/products/help/dragon/dragon-for-pc/enx/professionalgroup/main/Content/Vocabulary/adding_words_to_your_vocabulary.htm?Highlight=vocabulary%20document), specifically under the section titled "To add words and phrases in the Add word or phrase dialog box".


## Problem: Extension incompatibility 
Chrome extensions seem to auto-update, which can result in Dragon's input mechanism in future versions (e.g. v15.2....) not playing well with our note editor. The solution to this is to find an archived version of the old extension that we know works, to uninstall the incompatible version, and to install the recently downloaded, archived version. 

#### Broken:
- Chrome Extension/v15.2.0.4 with Dragon/v13.00.000.071

#### Working: 
- Chrome Extension/v15.0.0.58 with Dragon/v13.00.000.071

### Solution: Find archived extension, uninstall old version, install recently downloaded.
- *Finding archived extension*:
- *Uninstall old version*:
- *Install recently downloaded*: