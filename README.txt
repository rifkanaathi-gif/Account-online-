வீட்டுக் கணக்கு (Home Accounts) - GitHub மூலம் ஆன்லைனில் பகிர்ந்து பயன்படுத்த வழிகாட்டி
=====================================================================

முன்தேவை: github.com-ல் இலவசக் கணக்கு (எல்லோரும் ஒரே GitHub கணக்கின் டோக்கனைப் பயன்படுத்தலாம்).

பகுதி 1 - ஆப்பை வெளியிடுதல (GitHub Pages)
 1. github.com > New repository > பெயர்: home-accounts > Public > Create.
 2. "uploading an existing file" தேர்ந்து, இந்த ZIP-ஐப் பிரித்த எல்லா ஃபைல்களையும் ஏற்றி Commit செய்யுங்கள்.
 3. Settings > Pages > Source: "Deploy from a branch" > Branch: main, Folder: / (root) > Save.
 4. 1-2 நிமிடத்தில் https://உங்கள்பெயர்.github.io/home-accounts/ என்ற லிங்க் கிடைக்கும்.

பகுதி 2 - தரவு சேமிக்கும் தனிப்பட்ட repository
 1. New repository > பெயர்: home-accounts-data > **Private** > "Add a README file" டிக் செய்து > Create.
 (இங்குதான் குறியாக்கம் செய்யப்பட்ட கணக்குத் தரவு சேமிக்கப்படும்.)

பகுதி 3 - அணுகல் டோக்கன் (Token)
 1. GitHub > உங்கள் படம் > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token.
 2. Token name: home-accounts. Expiration: கிடைக்கும் நீண்ட காலம்.
 3. Repository access: "Only select repositories" > home-accounts-data மட்டும்.
 4. Permissions > Repository permissions > Contents: **Read and write**.
 5. Generate token. வரும் டோக்கனை உடனே நகலெடுத்துப் பாதுகாப்பாக வைத்துக்கொள்ளுங்கள் (மீண்டும் காட்டாது).

பகுதி 4 - முதல் போன்
 1. ஆப் லிங்கைத் திறந்து: உங்கள் பெயர் + PIN (எல்லோரும் பகிரும் ஒரே PIN) உருவாக்குங்கள்.
 2. Settings > Online Sync: GitHub username, repository பெயர் (home-accounts-data), டோக்கனை உள்ளிட்டு "Connect & Sync".
 3. நிலை "✔ Synced" என வர வேண்டும்.

பகுதி 5 - மற்ற 1-2 போன்கள்
 1. அதே ஆப் லிங்கைத் திறந்து "Join a shared account" அழுத்துங்கள்.
 2. தங்கள் பெயர் (வேறு பெயரும் இருக்கலாம்), GitHub username, repository பெயர், டோக்கன், பகிர்ந்த PIN உள்ளிடுங்கள்.
 3. இப்போது எல்லோரும் ஒரே கணக்கைப் பார்க்கலாம்; யார் பதிந்தார் என்பதும் பதிவில் தெரியும்.

போனில் நிறுவ: Android Chrome > menu > Install app; iPhone Safari > Share > Add to Home Screen.

முக்கிய குறிப்புகள்
 - பெயர்கள் வெறும் குறிப்புகள்; பாதுகாப்பு PINலும் டோக்கனும்தான்.
 - PIN-ஐ மறந்தால் தரவை மீட்க முடியாது (தரவு அதைக் கொண்டே குறியாக்கப்பட்டுள்ளது).
 - PIN-ஐ மாற்றினால், மற்ற போன்களில் Settings > Online Sync > Disconnect செய்து, "Join" மூலம் புதிய PIN-உடன் மீண்டும் இணைக.
 - டோக்கன் காலாவதியானால் புதியது உருவாக்கி, Disconnect செய்து மீண்டும் இணைக்கவும்.
 - டோக்கனைப் பொதுவில் பகிர வேண்டாம்; குடும்பத்தினருக்கு மட்டும் தனிப்பட்ட முறையில் தரவும்.
 - ஒரே நேரத்தில் இருவர் பதிந்தாலும் பதிவுகள் தானாக இணைக்கப்படும். ஆஃப்லைனில் பதிந்தவை இணையம் வந்ததும் ஒத்திசைக்கப்படும்.

English summary: host these files with GitHub Pages (public repo), keep data in a separate PRIVATE repo with a fine-grained token (Contents: Read and write). Connect via Settings > Online Sync; other phones use "Join a shared account".

பட்ஜெட்: Settings > Monthly Budget-ல் ஒவ்வொரு மாதத்துக்கும் தனி பட்ஜெட் உருவாக்கலாம். உருவாக்காத மாதத்துக்கு முந்தைய மாத பட்ஜெட் தானாக எடுத்துச் செல்லப்படும்.

PIN பற்றி: ஆப் 4 இலக்க PIN-ஆல் திறக்கும். 4 இலக்கம் என்பது 10,000 சாத்தியங்கள் மட்டுமே என்பதால், PIN ஆப் பூட்டுக்கும் கூடுதல் குறியாக்கத்துக்கும் உதவும்; ஆனால் உண்மையான பாதுகாப்பு data repository-ஐ Private ஆக வைப்பதிலும் டோக்கனை ரகசியமாக வைப்பதிலுமே உள்ளது.
பழைய கடவுச்சொல் இருந்தால்: ஆப்பைத் திறக்கும்போது ஒருமுறை பழைய கடவுச்சொல்லைக் கேட்டு, பின் புதிய 4 இலக்க PIN அமைக்கச் சொல்லும்.
History: Settings பக்கத்தின் மேலே "History" பட்டன் உள்ளது.
