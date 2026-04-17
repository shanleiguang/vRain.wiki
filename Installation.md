### Windows
- 下載安裝Strawberry Perl。
- 下載安裝ImageMagick-6.9.13-21-Q16-HDRI-x64-dll.rar（ImageMagick最新版本已經是v7，但CPAN對應的Image::Magick v7模塊在線安裝可能報編譯錯誤，C++編譯器找不到所需開發庫頭文件。）。
- 搜索下載ImageMagick-6.9.13對應版本的Perl模塊壓縮文件（ 下载地址：https://imagemagick.org/archive/perl/ ），本地編譯安裝該模塊（perl Makefile.Pl; gmake; gmake install）。
- 用CPAN在線安裝其他Perl模塊（PDF::Builder等）。

### MacOS  

- 下载源码（请替换为最新版本号）
- wget https://imagemagick.org/archive/ImageMagick-7.1.1-34.tar.gz
- tar -xzf ImageMagick-7.1.1-34.tar.gz
- cd ImageMagick-7.1.1-34
- 配置编译参数，这里同时安装了核心库和Perl模块
- ./configure --with-perl
- make
- sudo make install

3.example

% sw_vers  
ProductName:		macOS  
ProductVersion:		15.5  
BuildVersion:		24F74  

% perl -v  
This is perl 5, version 34, subversion 1 (v5.34.1) built for darwin-thread-multi-2level  
(with 2 registered patches, see perl -V for more detail)  

% brew info imagemagick  
==> imagemagick: stable 7.1.2-0 (bottled), HEAD  
Tools and libraries to manipulate images in many formats  
https://imagemagick.org/index.php  
Installed  
**/usr/local/Cellar/imagemagick/7.1.1-43 (809 files, 27.4MB)**  

% cpan  
\> m Image::Magick  
Module id = Image::Magick  
    CPAN_USERID  JCRISTY (Cristy <CENSORED>)  
    CPAN_VERSION 7.001001  
    CPAN_FILE    J/JC/JCRISTY/Image-Magick-7.1.1-28.tar.gz  
    UPLOAD_DATE  2024-02-11  
    MANPAGE      Image::Magick - objected-oriented Perl interface to ImageMagick. Use it to read, manipulate, or write an image or image sequence from within a Perl script.  
    INST_FILE    /Library/Perl/5.34/darwin-thread-multi-2level/Image/Magick.pm  
    **INST_VERSION 7.1.1**  
\> m PDF::Builder  
Module id = PDF::Builder  
    CPAN_USERID  PMPERRY (Phil M. Perry <pmperry@cpan.org>)  
    CPAN_VERSION 3.027  
    CPAN_FILE    P/PM/PMPERRY/PDF-Builder-3.027.tar.gz  
    MANPAGE      PDF::Builder - Facilitates the creation and modification of PDF files  
    INST_FILE    /Library/Perl/5.34/PDF/Builder.pm  
    **INST_VERSION 3.026**  