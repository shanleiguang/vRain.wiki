### Windows
- 下载安装 Strawberry Perl
- 下载安装 ImageMagick-6.9.13-21-Q16-HDRI-x64-dll.rar（ImageMagick最新版本已经是v7，但cpan对应的Image::Magick在线安装可能报错）
- 搜索下载 ImageMagick-6.9.13 对应的 Perl 模块压缩文件，本地编译安装该模块（perl Makefile.Pl; make; make install）
- 用 cpan 在线安装其他 Per l模块（PDF::Builder等）

### MacOS  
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