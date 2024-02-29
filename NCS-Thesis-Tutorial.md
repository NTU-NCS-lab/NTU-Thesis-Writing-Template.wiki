# NCS Thesis Tutorial

## Outline
* Cover
* Abstract
* Chapters
* Reference
* Others

## 0. Catalog
Go to the `NCS-Thesis-Style` folder and find the `main.tex`. Find the `includeonly` tag and you can see all the outline.


## 1. Cover
Go to the `ntusetup.tex` and you can modify all the information.

## 2. Abstract
Go to the `contents` folder and the `front` sub-folder and you can find the `abstract.tex`.

## 3. Chapters
Go to the `contents` folder, there you can find all the chapters you need.

## 9. Reference
To add the reference, open **Zotero** and right click on `My Library`. Click `Export Library` and check `Keep updated`. After clicking `OK`, a window pops up. Rename the name as `references` and save the file. Then the reference can be called by using `\cite`.
![image](https://github.com/NTU-NCS-lab/NTU-Thesis-Writing-Template/assets/60200896/2152d170-15bd-4933-a400-4698437ffa6c)

## A. Others
If you press `Ctrl` and click the context at the PDF window, the `tex` file you need will pop up at the coding window.

If you want to make a word red, use `\ncsred{}` and type your word in the braces.

If you don't want the sentences stack in a single row, click `View` at the top of your VScode IDE, choose `Word Wrap`.

If you want to show something that is not done, use `\todomark{}` 

Take off acceptance certificate: Go to `main.tex` and find `\includepdf[pages=-]{verification.pdf}`. Command this line and get rid of the certificate.