LaTeX is a high-quality typesetting system; it includes features designed for the production of technical and scientific documentation. More specifically I use Latex to take class notes and write class reports.

## How to Setup Latex
### Windows
1. Install TexLive from [TUG (TeX Users Group)](https://tug.org/texlive/acquire-netinstall.html) or from [Chocolatey](https://tug.org/texlive/acquire-netinstall.html). Basic scheme is recommended.

2. Install either Rubber or Latexmk

3. Install a pdf reader (Sumatra is the default set in my .vimrc)
    * [SumatraPDF](https://github.com/sumatrapdfreader/sumatrapdf) is recommended and can be installed through [Chocolatey](https://chocolatey.org/packages/sumatrapdf.install)

4. Install any desired linters or checkers (It is recommended to check for ALE compatibility)

### Ubuntu
1. Install TexLive through apt
    * This will install the basic scheme.

2. Install either Rubber or Latexmk

3. Install a pdf reader (Zathura is the default set in my .vimrc)
    * Zathura is recommended and can be installed through apt:
      `sudo apt install zathura`

4. Install any desired linters or checkers (It is recommended to check for ALE compatibility)
