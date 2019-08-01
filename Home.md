# Welcome to the Tamil morphological analyser and synthesizer

## Noun morphology:
* **Scope**: Plurals and Cases
* **Approach**: Paradigmatic and Rule-based.
  * Structure of a Nominal complex: Noun + (Plural suffix) + (Case suffix)
  * Note: Followed by this basic structure, there can be postpositional suffixes. This part is not included in this version
  * Plural suffix: கள்
  * Note: However, there are words which are plural by default without the plural suffix: பலர் “Many people”, சிலர் "Some people”.
* **Cases:**
  * **Case markers**: ஐ (ai), ஆல் (āl), ஓடு (Ōṭu), உடன் (uṭaṉ), கு (ku), இல் (il), இன் (iṉ), அது (atu), உடைய (uṭaiya), இடம் (iṭam)
  * Note: Instead of ஒடு, ஓடு is considered as a marker . 
  * **Case marking**: 
  * 9 Cases are considered as shown in the modern text. Instrumental case in old classification is divided into instrumental and sociative case.
  * The cases and the markers handled in this version are shown below:
  * Nominative: null
  * Accusative: ஐ (ai)
  * Instrumental: ஆல் (āl)
  * Sociative: ஓடு (Ōṭu), உடன் (uṭaṉ)
  * Dative: கு (ku), அக்கு (akku,), க்கு (kku), உக்கு (ukku)
  * Ablative: இல் (il), இன் (iṉ)
  * Genitive: அது (atu), உடைய (uṭaiya), இன் (iṉ)
  * Location: இடம் (iṭam), இல் (il)
  * Vocative: ஆ (ā), ஈ(ī)

  * Note: Ancient grammarians has listed 28 locative markers, however, the most common ones are used in this version.

* **Paradigm**:
  * The following features were used to create the noun paradigm based on the literature. However, some changes also have done. 
  * Pronouns need to be added to the paradigm

  | Class | Plural marker | Case markers |
  |------------|-----------|---------------|
  | கடா - பசு | க்-கள் | வை, வால், வுடன், வுக்கு|
  | எலி-நெய் | கள் | யை, யால், யுடன், யுக்கு |
  | ஈ | க்கள் | யை, யால், யுடன், யுக்கு|
  | நாள்-கால் | கள் |  ை, ா, ு,  ோ |
  | பலர் | - | ை, ா, ு,  ோ|
  | காடு | கள் | ட்டை, ட்டால், ட்டுக்கு, ட்டோடு|
  | வண்டு | கள் | ை, ா, ு,  ோ |
  | ஆறு | கள் | றை, றால், க்கு, றோடு |
  | கண் | கள் | ணை, ணால், ணுடன், ணுக்கு|
  | பொன் | கள் | னை, னால், னுடன், னுக்கு|
  | மாணவன் | ர்கள் | னை, னால், னுடன், னுக்கு |
  | புல் | ற்கள் | லை, லால், லுடன், லுக்கு |
  | முள் | ட்கள் | ளை, ளால், ளுடன், ளுக்கு |
  | நாள் | ட்கள் | ை, ா, ு,  ோ |
  | மரம் | ங்கள் | த்தை, த்தால், த்துக்கு, த்தோடு |
  | சுவர் | கள் | ற்றை, ற்றால், ற்றுக்கு, ற்றோடு |

 * **Words**
   * **கடா-பசு**: மடு,தெரு,பூ,குழு,உயிரணு,எண்ணுரு,கலைவிழா,கல்கத்தா,மது,வழு,வாயு,ரோஜா,கடா,பசு
   * **எலி-நெய்**: புலி,காபி,சிறுமி,அங்காடி,கோழி,மொழி,வழி,பழி,இறைச்சி,பள்ளி,நாற்காலி,அரசி,யானை,பாடசாலை,    
      பண்டகச்சாலை,படை, கோட்டை,கொட்டை,நடிகை,விடுமுறை,சந்தை,மந்தை,இலை,மலை,தலை,சாலை, 
    பொய்,மெய்,வெண்ணெய்,ரொட்டி,கட்டி,சட்டி,பாட்டி,வேட்டி,தாடி,மாலை,தலை,பை,மை,கை,எலி,நெய்
   * **ஈ**: ஈ, தீ,பீ,தேனீ
   * **நாய் - கால்**: பாய்,சேய்,நோய்,காய்,பேய்,தாய்,வாய்,கால்வாய்,கண்மாய்,தேங்காய்,ரூபாய்,நாய்
    கால்,போர்,தேர்,வேர்,நடிகர்,மாணவர்,கணவர்,மனிதர்,முகாம்,கால்,பால்,கோயில்,சேவல்,  
    தோல்,நூல்,மீன்,பையன்,வான்,மான்,தேன்,தோள்,தேள்,வாள்,செவிள்,தாள்,ஆண்,இதழ் 
   * **பலர்**: பலர், சிலர்,மக்கள்,குடிமக்கள்,பொதுமக்கள்
   * **காடு**: காடு, தகடு ,உதடு,நாடு,ஏடு,ஐயப்பாடு,தொடுகோடு,பாகுபாடு,மாடு
   * **வண்டு**: காசு,கதவு,கடுகு,உணவு,கிழங்கு,பந்து,கொத்து,வெண்ணிலவு,கள்ளு,எள்ளு,கொள்ளு,இருட்டு,தகராறு,தொண்டு
   * **ஆறு**: வயிறு,கயிறு,பயறு,வழக்காறு,ஆறு
   * **கண்**: கண், எண்,மண்,விண்,புண்,பெண்
   * **பொன்**: பொன்
   * **மாணவன்**: மாணவன், மனிதன்,கணவன்,நடிகன்,அரசன்
   * **புல்**: புல், பல்,கல்,வில்,சொல்,நெல்
   * **முள்**: முள்
   * **நாள்**: நாள், ஆள்,சித்தாள்,பொருள்
   * **மரம்**: மரம்,குணம்,பழம்,கோலம்,மதம்,மாதம்,நகரம்,கட்டிடம்,புத்தகம்,சிங்கம்,குடும்பம்,மாநிலம்,கூட்டம்,நூலகம்
   * **சுவர்**: சுவர், மதிற்சுவர்
   * Note: Not sure whether the following can be considered as noun classes though it is considered so.
   * **பல**: பல, சில,பிற,பின்வருவன,ஆகிய,பெரும்பாலான,போன்ற,மற்ற
   * **எல்லாம்**: எல்லாம்

* **To-do**:
  * Add a guesser to process similar words
  * Sort-out the issues with the following words: வாய்ோடு, வான்ோடு, வேர்ோடு, காய்ோடு, பொதுமக்கள்ோடு, பலர்ோடு, ணோடு, ணுக்கு, ணால், ணை
  * Pronouns need to be added
  * Collect more words, classify and add to these paradigm

* **How to use**:
  * In Linux:
  * Install foma through the package manager or via https://fomafst.github.io/
  * Enter the  following command to find the analysis of a random word:
  * echo "<word-here>" | flookup tamil-noun.fst

* Cite
  If you use or refer this tool, you can use the following citations for attribution:

  @INPROCEEDINGS{8736139,
  author={K. {Sarveswaran} and G. {Dias} and M. {Butt}},
  booktitle={2018 3rd International Conference on Information Technology Research (ICITR)},
  title={ThamizhiFST: A Morphological Analyser and Generator for Tamil Verbs},
  year={2018},
  volume={},
  number={},
  pages={1-6},
  doi={10.1109/ICITR.2018.8736139},
  month={Dec}}

  @proceedings{ws-2013-international-finite,
    title = "Proceedings of the 11th International Conference on Finite State Methods and Natural Language Processing",
    author = "Sarveswaran, K",
    month = September,
    year = "2019",
    address = "Dresden, Germany",
    publisher = "Association for Computational Linguistics"
}

* **References**
  * Rajendran, S., 2012. Preliminaries To The Preparation Of A Spell And Grammar Checker For TamiL. Upoaded in academia. edu and Reseach Gate.
  * அடிப்படைத் தமிழ் இலக்கணம்
  * https://fomafst.github.io/

  

