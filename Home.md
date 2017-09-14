Welcome to the Metro-UI-Theme-for-Archivers wiki!

Had been using WinRAR with [WinRAR Metro UI Theme by Dubaku](https://dubaku.deviantart.com/art/WinRAR-Metro-UI-Theme-by-Dubaku-313192927). Due to teh premium nature of WinRAR, decided to continue with a free alternative. 7-Zip being the most popular one, was the obvious alternative. However, I was put-off by the aesthetics (especially the filetype icons as I hardly *ever* needed to open the 7-Zip File Manager). To keep the transfer as smooth as possible, I went on to create a duplicate theme for 7-Zip. Ended up transitioning from WinRAR to 7-Zip to PeaZip to Zipware and *finally* to Bandizip.
### Other themes
* [7-ZIP by alexgal23](https://alexgal23.deviantart.com/gallery/56004817/7-ZIP)
* [7-Zip Filetype Theme - Windows 10](https://github.com/FadeMind/7-Zip-Themes-Windows10)
* 	[Bandizip Icon Packs](https://www.bandisoft.com/bandizip/icons/) (run the .iconpack by double clicking on it, instead of using the outdated method mentioned on the website).

### Extraction applications
* [WinRAR](http://www.rarlab.com/download.htm)
	* Best .RAR extraction speeds.
* [7-Zip](http://www.7-zip.org/download.html)
	* .RAR extraction was observed to be 2-4 times slower than other applications.
	* Default theme and filetype icons are not aesthetically satisfactory.
* [PeaZip](http://www.peazip.org/)
	*  Nice aesthetics and [themes](http://www.peazip.org/peazip-add-ons.html#peazip_themes) (best one being the default one). Interestingly, [over 70%](https://github.com/giorgiotani/PeaZip) of its code comprises of CSS. Contains a file manager too.
	* Major fault was observed while extracting multiple archives. Unlike other applications, as the archives get sequentially extracted PeaZip opens a new dialog-box for each archive separately and that too in front of *all* open windows. This makes the workflow of performing some other task while extraction happens in the background, quite frustrating. In contrast, other applications open one dialog, which can easily be minimized and a user can continue with some other task.
* [Zipware](https://www.zipware.org/)
	* [Aesthetically fine](https://www.zipware.org/screenshots.shtml). Unlike WinRAR, extracting multiple archives doesn't automatically close the dialog and has to be manually closed. Has a nice little visual trick in its *About* menu.
	* Aside from not being as comprehensive as other extraction applications, my major problem with it was the, [apparent absence](https://www.zipware.org/help/zipware-help.html) of its own command parameters. Wanting to create a customized context menu entry, ended up spending a fair bit of time but remaining ultimately unsuccessful. Couldn't figure out what simple command could be used to extract an archive through Zipware.
* [Bandizip](https://www.bandisoft.com/bandizip/) ([Features](https://www.bandisoft.com/bandizip/help/features/))
	* Definitely the most customizable. More comprehensive context menu customization options.
	* *Smart* extract option is pretty neat which automatically extracts archives containing single files (or all files included in one parent directory) into the root folder and those consisting of multiple files in a new folder.
	* Most apparent deficiency is the absence of calculating multiple type checksums feature. Easily remedied by using other dedicated applications or registry scripts to add shortcuts through context menu entries for hash checksum calculations (such as [Calculating.Hash.Checksums.reg](https://gist.github.com/AhmadFCheema/51efb8ae8c8eb1d0e90615155fb56ba5) or [Calculating.Hash.Checksums.Cascading.reg](https://gist.github.com/AhmadFCheema/d3e0a1eac74e686a2eb1b9bfa19293f5)).
	* In *Bandizip* > *Options* > *Settings (F5)* > *Advanced* > Check *Delete extracted files when extraction is canceled*. Otherwise, it will leave partially extracted incomplete files on the computer.
	* The website has some outdated content. It still [mentions](https://www.bandisoft.com/bandizip/tip/) using 7-Zip's command line, but it had been [replaced](https://www.ghacks.net/2016/08/15/bandizip-6-0/) by *bc.exe*.
* [ExtractNow](http://www.extractnow.com/) - Monitor directories for archives and automatically extract them. Not aesthetic.

#### Comparison tests
* [15 Archivers Tested to Find the Fastest Speeds and Smallest File Sizes](https://www.raymond.cc/blog/best-archiver-even-better-than-7zip-and-uharc/view-all/)
* [Benchmarks | PeaZip, WinRar, WinZip comparison  (PeaZip)](http://www.peazip.org/peazip-compression-benchmark.html)
* [Four Compression And Archiving Solutions Compared [2010]](http://www.tomshardware.com/reviews/archive-zip-compression,2572-6.html)