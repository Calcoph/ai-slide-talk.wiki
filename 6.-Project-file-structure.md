ai-slide-talk<br>
├─[.streamlit](#streamlit)<br>
│ └─[secrets.toml](#secretstoml)<br>
├─[data](#data)<br>
│ └─[embeddings](#embeddings)<br>
├─[pages](#pages)<br>
│ ├─[LectureUpload.py](#LectureUploadpy)<br>
│ └─[User Settings.py](#User-Settingspy)<br>
├─[slidechatter](#slidechatter)<br>
├─[ai_slide_talk.py](#ai_slide_talkpy)<br>
├─[auth_helpers.py](#auth_helperspy)<br>
├─[authorizaition_mockup.py](#authorizaiton_mockuppy)<br>
├─[chat_helpers.py](#chat_helperspy)<br>
├─[database.py](#databasepy)<br>
├─[gdrive_helpers.py](#gdrive_gelperspy)<br>
├─[history_helpers.py](#history_helperspy)<br>
└─[initialize.py](#initializepy)<br>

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
# pages
When adding a python file to this module, it will be available as a page from the streamlit UI
## LectureUpload.py
[File link](../blob/master/LectureUpload.py)

Page that lets you upload pdfs to the app.
## User Settings.py
[File link](../blob/master/User%20Settings.py)

Interface to modify the user password and openAI key.
# root
## ai_slide_talk.py
[File link](../blob/master/ai_slide_talk.py)

Main program. run `streamlit run ai_slide_talk.py` to start it.
## auth_helpers.py
[File link](../blob/master/auth_helpers.py)

Contains functions to aid with authorization.

* render_login_register()
* load_userdb()
* check_api_key(key)
* create_new_user(userinfo, check_key)


## chat_helpers.py
[File link](../blob/master/chat_helpers.py)
## history_helpers.py
[File link](../blob/master/history_helpers.py)
## initialize.py
[File link](../blob/master/initialize.py)

By calling `initialize_session_state`. It defines the `st.session_state` variables (if they don't exist). You can clear this state via the streamlit UI.

If the variables aren't initialized, they will be with the values on the `defaults` list. These values are lazyly evaluated (using lambdas or functions). The order is important, that's why `defaults` is a list and not a dict.