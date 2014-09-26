We use Gengo (http://gengo.com/) to translate Mconf-Web to other languages. If you want to collaborate follow these simple steps:

* Create an account at: http://gengo.com/
* Access Mconf-Web's page and click in "request access": http://gengo.com/string/p/mconf-web-1/
  * Include in the message the language you wish to translate Mconf-Web to (it can be a new language that doesn't exist in Mconf-Web yet).

We will then authorize your user to translate Mconf-Web to this language. Periodically we will download the files from Gengo and update Mconf-Web with them.

The languages maintained by the Mconf team are:

* English
* Portuguese (Brazil)


## Technical information

All the language files are inside the folder `config/locales` and they use the [YAML format](http://guides.rubyonrails.org/i18n.html). There is a folder for each language and each of these folders contains one or more language files. All the files in these folders are automatically loaded when the application starts.

We also use a gem called `translate` to:

* Keep all language files in the same standard format;
* Remove strings that are not used anymore;
* Detect strings that are not translated.

See more at: https://github.com/mconf/translate/wiki

### Development process

* Add or remove keys or change values in the language 'en' only;
* Upload these files to Gengo;
* Translate to other languages using Gengo always;
* Download all language files from Gengo and update the repository using the script `gengo`.

There is a script in `script/gengo` that downloads all locale files from Gengo and runs some rake tasks on them to cleanup and adapt to Mconf. This script should be used everytime there's a need to update the locales.

```bash
cd mconf-web
ruby script/gengo
```