download from https://www.cygwin.com/setup-x86_64.exe
execute setup-x86_64.exe on download folder.
Choose A Download Site : https://ftp.jaist.ac.jp

Search and Select as following below list

> > python36 3.6.13-2
> > python3-pyqt5 5.9.2-1
> > python3-sip 4.19.6-1
> > Python36-numpy 1.19.4-1

> > Emacs 27.2-1
> > Emacs-X11 27.2-1
> > Emacs-common 27.2-1
> > Emacs-w32 27.2-1
> > Emacs-anthy 9100h-2
> > Emacs-clang-format 8.0.1-1

> > Xorg-server 1.20.11-1
> > Xinit 1.4.1-1
> > Xlaunch 20160530-1
> > Inetutils 2.0-1
> > Rsh 0.17-3
> > X11vnc 0.9.14-2

> > git 2.31.1-2

> > tcsh 6.22.04-1
***
after finish to install
Execute on Win10: Cygwin64 Terminal

$ tcsh
> startxwin &
> setenv DISPLAY :0
> mintty &

> ln -fs /usr/bin/python3.6 /etc/alternatives/python3

> cd
> git clone https://github.com/seigot/tetris_game
> cd tetris_game
> chmod +x start.sh
> ./start.sh



