ai-slide-talk<br>
├─[.streamlit](#.streamlit)<br>
│ └─[secrets.toml](#secrets.toml)<br>
├─[data](#data)<br>
│ └─[embeddings](#embeddings)<br>
├─[pages](#pages)<br>
│ ├─[LectureUpload.py](#LectureUpload.py)<br>
│ └─[User Settings.py](#User-Settings.py)<br>
├─[slidechatter](#slidechatter)<br>
├─[ai_slide_talk.py](#ai_slide_talk.py)<br>
├─[auth_helpers.py](#auth_helpers.py)<br>
├─[authorizaition_mockup.py](#authorizaiton_mockup.py)<br>
├─[chat_helpers.py](#chat_helpers.py)<br>
├─[database.py](#database.py)<br>
├─[gdrive_helpers.py](#gdrive_gelpers.py)<br>
├─[history_helpers.py](#history_helpers.py)<br>
└─[initialize.py](#initalize.py)<br>

# .streamlit
Gitignored files for streamlit metadata
## secrets.toml
This file is gitignored, therefore you have to manually create it.

The **required** fields are as follows:
```
encryption_key = '???'
gmail_pw = 'password of your gmail account'
gmail = 'gmail account'
open_api_key = 'key from openAI'

mysql_dbName = 'whatever name you want'
mysql_host = 'localhost'
mysql_port = '80'
mysql_user = 'root'
mysql_password = 'password of the root account'

project_id = '???'
private_key_id = '???'
private_key = '???'
```
# data
Data generated when using the app
## embeddings
Embeddings generated from the PDFs
# root
## ai_slide_talk.py
Main program. run `streamlit run ai_slide_talk.py` to start it.
## auth_helpers.py
## chat_helpers.py
## history_helpers.py
## initialize.py