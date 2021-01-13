LaTeX is a high-quality typesetting system; it includes features designed for the production of technical and scientific documentation. More specifically I use Latex to take class notes and write class reports.

## How to Setup Latex
### Windows
1. Install TexLive from [TUG (TeX Users Group)](https://tug.org/texlive/acquire-netinstall.html) or from [Chocolatey](https://tug.org/texlive/acquire-netinstall.html).
    * Chocolatey will install the basic scheme by default. If this is the case install latekmk through **tlmgr** with the command:
    `tlmgr install latexmk`
    * If installing from TUG than you can customize your installation. Latexmk is required for proper Vimtex integration.

2. Make sure [Vimtex](https://github.com/lervag/vimtex) is installed as a plugin for Vim

3. Install one of the supported PDF viewers for Vimtex (Sumatra is the default set in my .vimrc)
    * [SumatraPDF](https://github.com/sumatrapdfreader/sumatrapdf) is recommended and can be installed through [Chocolatey](https://chocolatey.org/packages/sumatrapdf.install)

### Ubuntu
1. Install TexLive through apt
    * This will install the basic scheme. Make sure to install latekmk through the command:
      `sudo apt install latexmk`

2. Make sure [Vimtex](https://github.com/lervag/vimtex) is installed as a plugin for Vim

3. Install one of the supported PDF viewers for Vimtex (Zathura is the default set in my .vimrc)
    * Zathura is recommended and can be installed through apt:
      `sudo apt install zathura`
