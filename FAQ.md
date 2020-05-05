**How can I upload a document?**<br />
Simply copy the file in your explorer and paste it in RemaPy. If you 
paste a URL instead of a file, the webpage will be downloaded, converted
to pdf and uploaded onto your tablet in one step :) <br />

**Why are annotations slightly different?**<br />
I use the remarkable mainly to read and annotate papers or to write notes. Therefore this nice rendering as its done by the tablet and the official windows client was never on my roadmap. 
Feel free to write an issue or even better improve the renderer (```models/render.py```) 
. Any help is welcome :) <br />

**Why are converted webpages sometimes only the "terms of use" page?** <br />
This is currently a restriction and until now I had not really a good idea 
how I can *generally* overcome this problem: How to convert the webpage to 
a pdf after the terms of use is accepted by RemaPy. I set some cookies 
to true that are often used by webpages (see `file_explorer.py`) but I can not 
ensure to find all possible cookies that must be set... <br />

**I get an error message "import tkinter as tk ModuleNotFoundError"**
Tkinter should be installed with python3, if the error `import tkinter as tk ModuleNotFoundError: No module named 'tkinter'` is shown please follow [http://www.greenteapress.com/thinkpython/swampy/install.html](http://www.greenteapress.com/thinkpython/swampy/install.html) to install tkinter