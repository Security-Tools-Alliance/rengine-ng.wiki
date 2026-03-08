# 📋 Wordlist

## 📋 Wordlist

Tools like [dirsearch](https://github.com/maurosoria/dirsearch) or amass uses wordlist to bruteforce the directories or subdomains. reNgine-ng provides the opton to upload your own wordlists.

### ➕ Adding new Wordlist

To upload your Wordlists, on the top navigation menu, click on Engine and then Wordlists. Now click on "Add New Wordlist".

![Adding New Wordlist](static/usage/add_wordlist.png)

> [!NOTE]
>  "Fields"
> * **Wordlist Name**: The Wordlist name for you to identify.
> * **Short Name**: The short name is automatically generated, though you can change it. The short name is used to reference the wordlist in **Secator workflows and tasks**. For legacy scan data (consultation only), it was also used in legacy engine configuration.
> * Upload your wordlist in txt file format.

Wordlists are used in **Secator workflows and tasks**. In the UI, the Engine → Wordlists section also lets you manage wordlists; those referenced by legacy scans (view-only in 3.0) remain visible for consultation. See [Usage Secator](usage-secator) for details.

> [!TIP]
> "Common Wordlists"
> Some of the common wordlists for your scans.
> * [Seclists](https://github.com/danielmiessler/SecLists)
> * [Jason Haddix DNS Enumeration wordlist](https://gist.github.com/jhaddix/86a06c5dc309d08580a018c66354a056)
> * [Jason Haddix Content Discovery wordlist](https://gist.githubusercontent.com/jhaddix/b80ea67d85c13206125806f0828f4d10/raw/c81a34fe84731430741e0463eb6076129c20c4c0/content_discovery_all.txt)

> [!TIP]
> "Default Wordlist"
> reNgine-ng also has a default wordlist (deepmagic top 5000 prefix), which can be referenced in Secator workflows/tasks (or in legacy scan config, for consultation) using `wordlist: default`
