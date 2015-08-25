# Install 2.0.2
Download .tar.bz2 file from office site(http://www.sublimetext.com/)
$ tar -xvf xxx.tar.bz2
$ sudo mv Sublime\ Text\ 2 /opt/
$ sudo ln -s /opt/Sublime\ Text\ 2/sublime_text /usr/bin/sublime
$ sudo sublime /usr/share/applications/sublime.desktop
Then enter the following content.
---##############################
[Desktop Entry]
Version=2.0.2
Name=Sublime Text 2
# Only KDE 4 seems to use GenericName, so we reuse the KDE strings.
# From Ubuntu's language-pack-kde-XX-base packages, version 9.04-20090413.
GenericName=Text Editor

Exec=sublime
Terminal=false
Icon=/opt/Sublime Text 2/Icon/48x48/sublime_text.png
Type=Application
Categories=TextEditor;IDE;Development
X-Ayatana-Desktop-Shortcuts=NewWindow

[NewWindow Shortcut Group]
Name=New Window
Exec=sublime -n
TargetEnvironment=Unity
---###############################

install package control
shutcat Ctrl + `
Then enter the following code
import urllib2,os;pf='Package Control.sublime-package';ipp=sublime.installed_packages_path();os.makedirs(ipp) if not os.path.exists(ipp) else None;open(os.path.join(ipp,pf),'wb').write(urllib2.urlopen('http://sublime.wbond.net/'+pf.replace(' ','%20')).read())

User-setting
{
  "font_face": "WenQuanYi Micro Hei Mono",
  "font_size": 14,
  "tab_size": 2,
  "translate_tabs_to_spaces": true,
  "word_wrap": true
}

packages
Git
Sass
CoffeeScript