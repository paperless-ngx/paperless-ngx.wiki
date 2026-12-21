Paperless operates by watching a folder for new files so doesn’t care what scanner you use, but sometimes finding a scanner that will write to an FTP, NFS, or SMB server can be difficult.  
This page is here to help you find one that works right for you based on recommendations from other Paperless users.

<br>

[Hardware Scanner](#physical-scanners) | [Scan Apps](#mobile-phone-software) | [Scan to API](#api-scanning-setup)

<br>

# Physical Scanners

| Brand | Model | FTP | SFTP | NFS | SMB | SMTP | WebDAV | API<sup>[[1]](#fnote1)</sup> | Recommended By |
| ----- | ----- | :-: | :--: | :-: | :-: | :--: | :----: | :--------------------------: | -------------- |
| Brother | [ADS-1000W](https://www.brother-usa.com/products/ads1000w) | ✓ |   |   |   |   |   |   | [CitizenStile](https://github.com/CitizenStile), [ytzelf](https://github.com/ytzelf) 
| Brother | [ADS-1200](https://www.brother-usa.com/products/ads1200) | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ | [christf](https://github.com/christf)<br> linux, push-to-scan, FTP/SFTP/NFS/SMB/SMTP/api-upload via brscan-skey & script, see [Discussion](https://github.com/paperless-ngx/paperless-ngx/discussions/3946)
| Brother | [ADS-1500W](https://www.brother-usa.com/products/ads1500w) | ✓ |   |   | ✓ | ✓ |   |   | [danielquinn](https://github.com/danielquinn)
| Brother | [ADS-1600W](https://www.brother-usa.com/products/ads1600w) | ✓ |   |   | ✓ | ✓ |   |   | [holzhannes](https://github.com/holzhannes)
| Brother | [ADS-1700W](https://www.brother-usa.com/products/ads1700w) | ✓ | ✓ |   | ✓ | ✓ |   |   | [holzhannes](https://github.com/holzhannes)
| Brother | [ADS-1800W](https://www.brother-usa.com/products/ads1800w) | ✓ | ✓ |   | ✓ | ✓ |   |   | [ghmax](https://github.com/ghmax), [gatto](https://github.com/gatto)
| Brother | [ADS-2400N](https://www.brother-usa.com/products/ads2400n) | ✓ | ✓ |   | ✓ | ✓ |   |   | [oliboehm](https://github.com/oliboehm)
| Brother | [ADS-2600We](https://support.brother.com/g/b/producttop.aspx?c=gb&lang=en&prod=ads2600we_eu_as_cn) | ✓ | ✓ |   | ✓ | ✓ |   |   | [nodecentral](https://github.com/nodecentral)
| Brother | [ADS-2700W](https://www.brother-usa.com/products/ads2700w) | ✓ | ✓ |   | ✓ | ✓ |   |   | [ajfriesen](https://github.com/ajfriesen)
| Brother | [ADS-2800W](https://www.brother-usa.com/products/ads2800w) | ✓ | ✓ |   | ✓ | ✓ |   |   | [philpagel](https://github.com/philpagel)
| Brother | [ADS-3300W](https://www.brother-usa.com/products/ads3300w) | ✓ | ✓ |   | ✓ | ✓ |   |   | [bcthebc](https://github.com/bcthebc)
| Brother | [ADS-4300N](https://www.brother-usa.com/products/ads4300n) | ✓ | ✓ |   | ✓ | ✓ |   |   | [derlucas](https://github.com/derlucas)
| Brother | [ADS-4700W](https://www.brother-usa.com/products/ads4700w) | ✓ | ✓ |   | ✓ | ✓ |   |   | [ocelotsloth](https://github.com/ocelotsloth)
| Brother | [MFC-J5330DW](https://www.brother-usa.com/products/mfcj5330dw) | ✓ | ✓ |   | ✓ | ✓  |   |   | [fanuch](https://github.com/fanuch)
| Brother | [MFC-J5740DW](https://www.brother.de/drucker/tintenstrahldrucker/mfc-j5740dw) | ✓ | ✓ | | ✓ | ✓ |   |   | foosinn |
| Brother | [MFC-J5910DW](https://www.brother.co.uk/printers/inkjet-printers/mfcj5910dw) | ✓ |   |   |   |   |   |   | [bmsleight](https://github.com/bmsleight)
| Brother | [MFC-J6920DW](https://www.brother.ca/en/p/MFCJ6920DW) | ✓ |   |   | ✓ |   |   |   | sayael
| Brother | [MFC-J6930DW](https://www.brother.ca/en/p/MFCJ6930DW) | ✓ |   |   |   |   |   |   | [ayounggun](https://github.com/ayounggun)
| Brother | [MFC-L2750DW](https://www.brother.de/drucker/laserdrucker/mfc-l2750dw) | ✓ |   |   | ✓ | ✓ |   |   | [muued](https://github.com/muued)
| Brother | [MFC-L2860DW](https://store.brother.co.uk/catalogs/brotheruk/devices/laser/mfc/mfcl3740cdwe) | ✓ |   |   |  | ✓ |   |   | [m-ober](https://github.com/m-ober)
| Brother | [MFC-L2900DW](https://www.brother-usa.com/products/mfcl2900dw) | ✓ |   |   | ✓ |   |   |   | [tousheroux](https://github.com/tousheroux)
| Brother | [MFC-L2960DW](https://store.brother.co.uk/devices/laser/mfc/mfcl2960dw) | ✓ |   |   | ✓ | ✓ |   |   | [Jacob-JA-Shanks](https://github.com/Jacob-JA-Shanks)
| Brother | [MFC-L3740CDW](https://www.brother-usa.com/products/mfcl3740cdw) | ✓ |   |   | ✓ | ✓ |   |   | [essys](https://github.com/essys)
| Brother | [MFC-L3750CDW](https://www.brother.de/support/mfcl3750cdw) | ✓ |   |   | ✓ | ✓ |   |   | [REOLDEV](https://github.com/REOLDEV)
| Brother | [MFC-L5850DW](https://www.brother-usa.com/products/mfcl5850dw) | ✓ |   |   |   | ✓ |   |   | [holzhannes](https://github.com/holzhannes)
| Brother | [MFC-L8690CDW](https://www.brother.de/support/mfc-l8690cdw)| ✓ |   |   | ✓ |   |   |   | [toertsche](https://github.com/toertsche)
| Brother | [MFC-5890CN](https://www.brother-usa.com/products/mfc5890cn) | ✓ |   |   |   | ✓ |   |   | [huettenwirt](https://github.com/huettenwirt)
| Brother | [MFC-8950DW](https://www.brother-usa.com/products/mfc8950dw) | ✓ |   |   | ✓ | ✓ |   |   | [philpagel](https://github.com/philpagel)
| Brother | [MFC-9140CDN](https://www.brother.co.uk/printers/laser-printers/mfc9140cdn) | ✓ |   |   | ✓ |   |   |   | [Obidose](https://github.com/obidose)
| Brother | [MFC-9142CDN](https://www.brother.co.uk/printers/laser-printers/mfc9340cdw) | ✓ |   |   | ✓ |   |   |   | [REOLDEV](https://github.com/REOLDEV)
| Brother | [MFC-9340CDW](https://www.brother.co.uk/printers/laser-printers/mfc9140cdn) | ✓ |   |   |   |   |   |   | [BBooDad](https://github.com/BBooDad)
| Brother | [DCP-L3510CDW](https://www.brother.co.uk/printers/laser-printers/dcp-l3510cdw) | ✓ |   |   | ✓ | ✓ |   |   | [puralpha](https://github.com/puralpha)
| Brother | [DCP-9020CDW](https://store.brother.de/catalogs/brothergermany/geraete/laser/dcp/dcp9020cdw) | ✓ |   |   | ✓ | ✓ |   |   | [silaskreuze2008](https://github.com/silaskreuze2008)
| Canon | [DR-S250N](https://www.canon.de/business/products/scanners/document-scanners/imageformula-dr-s250n/) | ✓ | ✓ |  | ✓ | ✓ |   |   | [an3k](https://github.com/an3k)<br>also supports FTPS (explicit & implicit) and comes with "on machine OCR"
| Canon | [Maxify MB 2750](https://www.canon-europe.com/printers/inkjet/maxify/maxify_mb2750_series/specifications) |   |   |   | ✓<sub>[[2]](#fnote2)</sub> | ✓ |   |   | [renepusch](https://github.com/renepusch)
| Canon | [Maxify MB 5350](https://www.canon.de/printers/inkjet/maxify/maxify_mb5350/specification.html) |   |   |   | ✓<sub>[[2]](#fnote2)</sub> | ✓ |   |   | [eingemaischt](https://github.com/eingemaischt)
| Canon | [Maxify MB 5150](https://www.canon.co.uk/printers/inkjet/maxify/maxify_mb5150_series/) |   |   |   | ✓<sub>[[2]](#fnote2)[[3]](#fnote3)</sub> | ✓ |   |   | [mhelff](https://github.com/mhelff)
| Canon | [MF443DW](https://www.canon.de/business/products/office-printers/multifunction/black-and-white/i-sensys-mf440-series/specifications/) | ✓ |   |   | ✓ | ✓ |   |   | [PMiBu](https://github.com/PMiBu)
| Canon | [MF633C/635C](https://www.canon.de/business-printers-and-faxes/i-sensys-mf630-series/specifications/) | ✓ |   |   | ✓ | ✓ |   |   | [Skram-de](https://github.com/Skram-de)
| Canon | [MF645Cx](https://store.canon.de/canon-i-sensys-mf645cx-4-in-1-farblaser-multifunktionssystem/3102C026/) | ✓ |   |   | ✓ | ✓ |   |   | [gruessung](https://github.com/gruessung)
| Canon | [MF754CDW](https://store.canon.de/canon-i-sensys-mf754cdw-farblaser-multifunktionssystem/5455C020/) |  |   |   | ✓ |   |   |   | [lordleicester](https://github.com/lordleicester)
| Doxie | [Q2](https://www.getdoxie.com/product/doxie-q/) |   |   |   |   |   |   | ✓ <sup>[[4]](#fnote4)</sup> | [Unkn0wnCat](https://github.com/Unkn0wnCat)
| Epson | [ES-580W](https://epson.com/Support/Scanners/ES-Series/Epson-WorkForce-ES-580W/s/SPT_B11B258201) | ✓  |   |   | ✓ | ✓ |   |   | [fignew](https://github.com/fignew) [okcodemaybe](https://github.com/okcodemaybe)
| Epson | [ES-C380W](https://epson.com/Support/Scanners/ES-Series/Epson-ES-C380W/s/SPT_B11B269201) | ✓ | ✓ |   | ✓ | ✓ | ✓ |   | [viktor-c](https://github.com/viktor-c), [leonbittner](https://github.com/leonbittner) 
| Epson | [WF-7710DWF](https://www.epson.de/en/products/printers/inkjet-printers/for-home/workforce-wf-7710dwf) | ✓ |   |   | ✓ |   |   |   | [Skylinar](https://github.com/Skylinar)
| Epson | [WF-3640](https://epson.com/Support/Printers/All-In-Ones/WorkForce-Series/Epson-WorkForce-WF-3640/s/SPT_C11CD16201) | ✓ |   |   | ✓ | ✓ |   |   | [xbmcnut](https://github.com/xbmcnut)
| Epson | [WF-4830](https://www.epson.co.uk/en_GB/support/sc/epson-workforce-pro-wf-4830dtwf/s/s1831) | ✓ |   |   | ✓ |   |   |   | [Tomlawesome](https://github.com/tomlawesome)
| Epson | [WF-4833](https://epson.com/For-Work/Printers/Inkjet/WorkForce-Pro-WF-4833-All-in-One-Printer/p/C11CJ05202) | ✓ |   | ✓ | ✓ |   |   |   | [Silycr](https://github.com/silycr)
| Epson | [WP-4595](https://www.epson.co.uk/en_GB/support/sc/epson-wp-4595dnf/s/s1064) | ✓ |   |   | ✓ | ✓ |   |   | [RunnerLexico](https://github.com/RunnerLexico)
| Epson | [WF-7840](https://epson.com/For-Work/Printers/Inkjet/WorkForce-Pro-WF-7840-Wireless-Wide-format-All-in-One-Printer/p/C11CH67201) | ✓ |   | ✓ | ✓ |   |   |   | [Silycr](https://github.com/silycr)
| Fujitsu | [ix500](https://www.pfu.ricoh.com/global/scanners/scansnap/ix500/) | ✓ |   |   |   |   |   |   | [eonist](https://github.com/eonist)<br>Wi-Fi scan to consume folder on Linux without ScanSnap software: [ix500-netscan](https://github.com/dasmaddin/ix500-netscan)
| Fujitsu | [N1800](https://www.pfu.ricoh.com/global/scanners/fi/discontinued/n1800/) | ✓ |   |   | ✓ | ✓ |   |   | [thiemo](https://github.com/thiemo)
| Fujitsu | [N7100](https://www.pfu.ricoh.com/global/scanners/fi/discontinued/n7100/) | ✓ |   |   | ✓ | ✓ |   |   | [thiemo](https://github.com/thiemo)
| Fujitsu | [S1300i](https://www.fujitsu.com/global/products/computing/peripheral/scanners/soho/s1300i/) |  |   |   |  |   |   |   | USB only, see [Discussion](https://github.com/paperless-ngx/paperless-ngx/discussions/12113#discussioncomment-15852423)
| HP | [MFP M277 dw](https://support.hp.com/us-en/drivers/selfservice/hp-color-laserjet-mfp-m277-series/7089945/model/7089949) | |   |   | ✓ | ✓ |   |   | [glassbox_sco](https://github.com/glassbox_sco)
| Kyocera | [ECOSYS m6526cdn](https://www.kyoceradocumentsolutions.de/de/support/downloads.name-L2RlL2RlL21mcC9FQ09TWVNNNjUyNkNETg==.html) | ✓ | | | ✓ | ✓ |   |   | [randrej](https://github.com/randrej) |
| Lexmark | [MB2442adwe](https://www.lexmark.com/en_us/printer/11844/Lexmark-MB2442adwe) | ✓ |   |   | ✓ | ✓  |   |   | [tooomm](https://github.com/tooomm)
| PFU Limited (Ricoh) / Fujitsu | [ScanSnap iX1600](https://www.pfu-us.ricoh.com/scanners/scansnap/iX1600) |   |   |   | ✓<sup>[[5]](#fnote5)</sup> | (✓)<sup>[[6]](#fnote6)</sup>  |   |   | [jerodg](https://github.com/jerodg)<br>Wi-Fi scanning on Windows, Linux and macOS without ScanSnap Home, upload through the API: [Lectoscan](https://github.com/Ariazonaa/lectoscan) |

[<a name="fnote1">1</a>]: _Scanners with API Integration allow to push scanned documents directly to Paperless API, sometimes referred to as Webhook or Document POST, see [API Scanning Setup](https://github.com/paperless-ngx/paperless-ngx/wiki/Scanner-&-Software-Recommendations#api-scanning-setup)._

[<a name="fnote2">2</a>]: _Canon Multi Function Printers show strange behavior over SMB. They close and reopen the file after every page. It’s recommended to tune the polling and inotify configuration values for your scanner. The scanner timeout is 3 minutes, so 180 is a good starting point._

[<a name="fnote3">3</a>]: _Older Canon MFPs like the MB5150 can only scan to SMBv1 shares. This is now no longer available or disabled by default in most modern OS and NAS systems. To still use these devices without compromising you main storage by enabling SMB v1 either use a smb proxy like [scan-to-smb1](https://github.com/jan-di/scan-to-smb1) or a dedicated smb v1 docker image like [maxify-smbv1](https://github.com/mhelff/maxify-smbv1)._

[<a name="fnote4">4</a>]: _Doxie Q2: The caveat is that support will not be provided at all (as it's unsupported feature by them), and it may disappear in a firmware update. HTTPS is also not implemented on the device despite what the UI may get you to believe. They have not plans on finishing the webhook feature according to Paul S aka CEO of Doxie & Co due to no demand to do so. CANNOT recommend as a result. - samip5/kryptonian_

[<a name="fnote5">5</a>]: _Requires Firmware ```0P00``` and ScanSnap Home ```v2.12.0``` or newer (25July2023). See [Network Requirements](https://www.pfu.ricoh.com/imaging/downloads/manual/scansnap_help/en/pc/topic/ope_basic_networkfolder.html) and [Firmware Changelog](https://www.pfu.ricoh.com/global/scanners/scansnap/dl/firmware/ix1600.html)._

[<a name="fnote6">6</a>]: _Can prepare an email for use with a desktop email application or requires signing up for a free ScanSnap cloud account and is limited to 300 emails/month; not explicitely SMTP or IMAP compatable._

<br>

# Mobile Phone Software

You can use your phone to “scan” documents. The regular camera app will work, but may have too low contrast for OCR to work well. If you do not mind using cloud storage services like Dropbox or OneDrive, they have simple scanning capabilities build into their apps as well.  
Apps specifically for scanning are recommended.

| Name | OS | FTP | NFS | SMB | SMTP | WebDAV | API<sup>[[7]](#fnote7)</sup> | Custom HTTP Headers | Recommended By |
| ---- | -- | :-: | :-: | :-: | :--: | :----: | :--------------------------: | :-----------------: | -------------- |
| [Genius Scan](https://www.thegrizzlylabs.com/genius-scan) | [Android](https://play.google.com/store/apps/details?id=com.thegrizzlylabs.geniusscan.free), [iOS](https://apps.apple.com/app/genius-scan-pdf-scanner/id377672876) | ✓ |  | ✓ | ✓ | ✓ |   |   | [hannahswain](https://github.com/hannahswain) |
| Less Paper | [iOS](https://apps.apple.com/app/less-paper/id6464425056) |   |   |   |   |   | ✓ |   | [mirisbowring](https://github.com/mirisbowring) |
| [OpenScan](https://github.com/Ethereal-Developers-Inc/OpenScan) | [Android](https://play.google.com/store/apps/details?id=com.ethereal.openscan) |   |   |   |   |   |   |   | [benjaminfrank](https://github.com/benjaminfrank) |
| Paperless Document Scanner | [iOS](https://apps.apple.com/us/app/paperless-document-scanner/id6752807454) |   |   |   |   |   | ✓ |   | [victortowers](https://github.com/victortowers) |
| [Paperparrot](https://paperparrot.me) | [iOS](https://apps.apple.com/app/paperparrot/id1663665267) |   |   |   |   |   | ✓ | ✓ | [thiemo](https://github.com/thiemo) |
| [QuickScan](https://www.quickscanapp.com) | [iOS](https://apps.apple.com/app/quickscan-scanner-text-ocr/id1513790291) |   |   | ✓ |   | ✓ | ✓ |   | [holzhannes](https://github.com/holzhannes) |
| Scanly | [iOS](https://apps.apple.com/app/scanly-pdf-scanner/id6744536164) |   |   |   |   |   | ✓ |   | [adamgolczak](https://github.com/adamgolczak) |
| [Swift Paperless](https://github.com/paulgessinger/swift-paperless) | [iOS](https://apps.apple.com/app/swift-paperless/id6448698521) |   |   |   |   |   | ✓ | ✓ | [benonymity](https://github.com/benonymity) |
| [ScanToPaperless](https://github.com/garo/scantopaperless) | [Android](https://github.com/garo/scantopaperless/releases/tag/v0.0.3) |   |   |   |   |   | ✓ |   | [fschn90](https://github.com/fschn90) |

On **Android**, you can use these applications in combination with one of the [Paperless-ngx compatible apps](https://github.com/paperless-ngx/paperless-ngx/wiki/Related-Projects#mobile--desktop-apps) to “Share” the documents produced by these scanner apps with Paperless.

On **iOS**, you can share the scanned documents via iOS Sharing to e.g. mail, WebDav or FTP apps to make them available in Paperless. Apple's Files app support connecting to network shares as well.
There is also an **iOS Shortcut** that allows you to directly upload text, PDF and image documents available [here](https://www.icloud.com/shortcuts/dab4224978ff48ad8bacf1e224529324). Please note, the shortcut only works for documents downloaded to iCloud / the device, in other words not directly from a URL.

[<a name="fnote7">7</a>]: _Apps with **Paperless API** support can upload documents directly to Paperless without another application, just by providing the URL and an authentication (credentials or token)._

<br>

# API Scanning Setup

This sections contains information on how to set up scanners to post directly to [Paperless API](https://docs.paperless-ngx.com/api/#api-file-uploads).

## Doxie Q2

This part assumes your Doxie is connected to WiFi and you know its IP.

1. Open your Doxie web UI by navigating to its IP address
2. Navigate to Options -> Webhook
3. Set the URL to `http://[your-paperless-ngx-instance]/api/documents/post_document/` (HTTPS is not supported)
4. Set the File Parameter Name to `document`
5. Add the username and password to the respective fields (Consider creating a user just for your Doxie) and click Submit at the bottom of the page

Congrats, you can now scan directly from your Doxie to your Paperless-ngx instance!