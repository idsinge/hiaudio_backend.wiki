Email exchange is used for login (by receiving an verification code) or sending invitations for new collaborators.

### 1.- Edit `config.py` with the following information:

```bash
EMAIL_MODULE_ACTIVE = True # default is False

# For Mail settings go to Email provider and get the details:
MAIL_SERVER = ""
MAIL_PORT = 0
MAIL_USERNAME = ""
```
### 2.- Edit `.env` with the email server password:

```bash
EMAIL_PASSWD=*****
```

For OVH: https://www.ovh.com/manager/#/web/email_domain/