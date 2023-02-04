Tizen Toys
----------

Tizen Toys project is the **open source** development tools for Tizen

* (12-10-11) - tizen-manifest user guide updated
* (12-10-11) - Sentimental Tizen SDK Installer is deprecated
* (12-10-11) - tizen-gerrit-manifest was moved to tizen-manifest
* (12-09-28) - tizen-gerrit-manifest is added instead of tizen-manifest
* (12-05-10) - updated for tizen 1.0 larkspur release
* (12-03-27) - updated for tizen sdk beta release

Sentimental Tizen SDK Installer (Deprecated)
-------------------------------

The Sentimental Tizen SDK Installer is **open source** alternative SDK installer for Tizen. 

![Screenshot of Sentimental Tizen SDK Installer on Mac OS X Lion][sshot-on-lion]

### Features ###

 * **[PackageKit][packagekit]** supports for all linux distros
 * Cross platform - Linux, **Mac OS X**, Windows and other platforms (32/64Bit) Qt4 supports.
 * HTTP/Socks5 **Proxy** supports
 * Very detailed and *frankly* installation log/status display
 * **Compatible** with 1.0 larkspur release for Linux (12-05-10 updated)
 * Most **Sentimental** SDK installer ever

Why this is **Sentimental** SDK installer?

If you run this program with --with-meego argument (default: disabled), You can see the MeeGo's monologs during installation. You may have **funny** time with this until end of installation. We should do not forget MeeGo and what MeeGo did many open source contributions.

### Build & Usage ###

    $ git clone git://gitorious.org/tizen-toys/sentimental-tizen-sdk-installer.git
    $ # Before you start to build,  you need to zlib.h on your system. Install zlib1g-dev (ubuntu) or zlib-devel (fedora)
    $ # if you have compilation problems regarding to Qt4, install libqt4-dev, qt4-qmake (on ubuntu)
    $ cd sentimental-tizen-sdk-installer/
    $ qmake
    $ make
    $ ./sentimental-tizen-installer --help
    ./sentimental-tizen-installer (options) (PackageIndexURL)
    
    default tizen package index url is:
      http://112.106.1.254/tizensdkpackages/current/linux-packages/Packages.list
    Options:
      -h, --help             : This help message
      --with-meego           : With MeeGo character
      --without-packagekit   : Install depends system packages using packagekit

### More Screen captures ###

Linux distribution's depends packages selection using PackageKit. If your system don't have PackageKit, you can skip this step. But you have to install depends deb or rpm pacakges by your self.

 ![Package selection step which supports PackageKit on Ubuntu][sshot-with-pk]

Authorization using [PolicyKit][policykit] (Auth dialog is launched by PackageKit)

 ![Authorization with PolicyKit on Ubuntu][sshot-with-pk``2]

 ![Installing deb packages with PolicyKit on Ubuntu][sshot-with-pk3]

HTTP/Socks5 Internet Proxy settings - (Actually, I didn't test this yet. If you tried this, please let me know whether it worked or not)

 ![Socks5 internet proxy settings on Mac OS X Lion][sshot-with-proxy-on-lion]

Detailed installation packages selection - You can see the sub packages what official Tizen SDK installer doesn't show you.

 ![installation packages selection on Mac OS X Lion][sshot-selection-on-lion]

Detailed installation progress contains post install/remove script's ourput/errors (In case of Mac OS X version, Since Tizen SDK doesn't supports the Mac OS X yet, Mac OS X version just extracts the files in Tizen Packages.)

 ![Detailed installation progress on Ubuntu][sshot-detailed-progress-on-ubuntu]

 ![Detailed installation progress on Ubuntu][sshot-detailed-progress2-on-ubuntu]

Installation reports - Can you trust this program? You can check which files added/removed by this program very very detaily.

 ![Dtailed installation reports on Mac Os X Lion][sshot-detailed-reports-on-lion]

I18N, Currently, 2 languages are supported (English/Korean). Please contribute translation file for your country or tribe.

 ![Korean translations on Ubuntu][sshot-i18n-on-ubuntu]


  [packagekit]: http://www.packagekit.org
  [policykit]: http://www.freedesktop.org/wiki/Software/PolicyKit
  [sshot-on-lion]: https://lh5.googleusercontent.com/-PpUiUCAW1nU/UHa-aOxyNGI/AAAAAAAAWHo/lVDEQ864JVI/s480/screen-capture-4.png
  [sshot-with-pk]: https://lh5.googleusercontent.com/-h5XGtP3rYB0/UHa-c9PHpyI/AAAAAAAAWHw/d3H_O1niyTg/s480/screen-capture-5.png
  [sshot-with-pk2]: https://lh4.googleusercontent.com/-oAtRl2QrAJE/UHa-hwxenkI/AAAAAAAAWH4/jAO-8eXOdQ0/s480/screen-capture-15.png 
  [sshot-with-pk3]: https://lh3.googleusercontent.com/-X2kxqVjYpeI/UHa-jF9ke0I/AAAAAAAAWIA/ZeJCTNxbjDc/s480/screen-capture-16.png
  [sshot-with-proxy-on-lion]: https://lh5.googleusercontent.com/-917UBC84FlI/UHa-lWAB1II/AAAAAAAAWII/L37UVoUjQKM/s480/screen-capture-18.png
  [sshot-selection-on-lion]: https://lh3.googleusercontent.com/-D5zw1O8XaGs/UHa-mxBBg4I/AAAAAAAAWIQ/d_NzeujWZc8/s480/screen-capture-19.png
  [sshot-detailed-progress-on-ubuntu]: https://lh3.googleusercontent.com/-8VqEk-nsMTw/UHa-pcBLlOI/AAAAAAAAWIY/IIJRGWhtJMo/s480/screen-capture-23.png
  [sshot-detailed-progress2-on-ubuntu]: https://lh6.googleusercontent.com/-FEaMHIm0oNw/UHa-q1CwcnI/AAAAAAAAWIg/cxhVn7vA0T8/s480/screen-capture-25.png
  [sshot-detailed-reports-on-lion]: https://lh5.googleusercontent.com/-s-c_Lbk8IF4/UHa-tgi817I/AAAAAAAAWIo/w81HiOrN7Ts/s480/screen-capture-20.png
  [sshot-i18n-on-ubuntu]: https://lh3.googleusercontent.com/-k58neIPymtI/UHa-xCPAM6I/AAAAAAAAWIw/qunaz8rg8rQ/s480/screen-capture-14.png

### Mirroring ###

You can create mirror for your local team.  The [tizen-sdk-mirror][tizen-sdk-mirror-code] is simple python script to create mirror.

e.g)
    $ ./tizen-sdk-mirror /var/www/tizen-mirror  (/var/www is apache's document root in Ubuntu)
    
    $ ./sentimental-tizen-sdk-installer http://your-host/tizen-mirror/pkg_list_linux

  [tizen-sdk-mirror-code]: http://gitorious.org/tizen-toys/sentimental-tizen-sdk-installer/blobs/master/tizen-sdk-mirror

### Contribution items ###

I need your help for these items

 * All linux distribution's exact name of package dependencies what Tizen SDK Installer needs - For more details, please see the [dependencies/README][adding-exact-distro-dependencies] to add your linux distro's depends package names
 * Native packaging as RPM or DEB, adding repositories by using [OBS][obs-url] or [launchpad][launchpad-url]
 * Adding more [translations][ts-files-now-support]
 * More sentimental [MeeGo character's balloon comments][meego-message-url] and translations

  [adding-exact-distro-dependencies]: http://gitorious.org/tizen-toys/sentimental-tizen-sdk-installer/trees/master/dependencies
  [obs-url]: http://build.opensuse.org/
  [launchpad-url]: http://launchpad.net/
  [ts-files-now-support]: http://gitorious.org/tizen-toys/sentimental-tizen-sdk-installer/trees/master/translations
  [meego-message-url]: http://gitorious.org/tizen-toys/sentimental-tizen-sdk-installer/blobs/master/meego.cpp


tizen-manifest
----------------

This project's git repository serves just one important xml file.  It could be used to download all Tizen's git repositories with the 'repo' tool. This xml file contains all (available) Tizen's git repositories which [Tizen Gerrit Code Review][tizen-gerrit-site] site provides. By [automatic tizen gerrit checking script][auto-update-tool], this xml file keep contain fresh git repository URLs from Tizen Gerrit.

The repo is simple python command line script to use 'Gerrit' easily. It could be used to download(clone) all git repositories what the Gerrit provides by one command: "repo sync". This command also could be used to sync latest codes on your all local git repositories what you've download using repo.

For more informations about the 'repo' and 'Gerrit', visit this page: [http://source.android.com/source/version-control.html][repo-introduction]

  [repo-introduction]: http://source.android.com/source/version-control.html
  [tizen-gerrit-site]: https://review.tizen.org/gerrit/
  [auto-update-tool]: https://gitorious.org/tizen-toys/tizen-manifest/blobs/master/auto_update.py

### Register Account for Tizen Gerrit ###

To use repo with tizen-manifest, You have to have account for Tizen Gerrit. Then you need to upload your ssh public key into Tizen Gerrit site.
You can register for an account at: [https://www.tizen.org/user/register][tizen-gerrit-register]
And Sign in to [https://review.tizen.org/gerrit/][tizen-gerrit-site], click "settings" at the right top corner, select "SSH Public keys" and add your public key.

Then, You have to verify once your Gerrit connection by executing this command:

    $ ssh -p 29418 <your tizen id>@review.tizen.org

  [tizen-gerrit-register]: https://www.tizen.org/user/register

### Initialize repo with the tizen-manifest ###

To install, initialize, and configure Repo, follow these steps:

    $ mkdir ~/bin
    $ PATH=~/bin:$PATH

Download the Repo script and ensure it is executable:

    $ curl https://dl-ssl.google.com/dl/googlesource/git-repo/repo > ~/bin/repo
    $ chmod a+x ~/bin/repo

Create an empty directory to hold your working files.

    $ mkdir WORKING_DIRECTORY
    $ cd WORKING_DIRECTORY

Run repo init to bring down the latest version of Repo with all its most recent bug fixes. You must specify a tizen-manifest URL for the manifest.

    $ repo init -u git://gitorious.org/tizen-toys/tizen-manifest

To pull down files to your working directory from the repositories as specified in the tizen-manifest you've initialized, run

    $ repo sync

NOTE: The first 'repo sync' may need to quite long time. (about 1~2 hours) Because Tizen Gerrit contains about 1000 git repositories. You may need to check whether your disk's free space is enough.

NOTE2: if your tizen gerrit account and user id of your PC are different, you need to edit ~/.ssh/config

    $ cat ~/.ssh/config
    Host review.tizen.org
    Hostname review.tizen.org
    Port 29418
    User jooncheol     <= Tizen Gerrit account

After completed 'sync', you can see the all Tizen's git repositories on your disk.

    $ ls
    adaptation  base  external   kernel  profile  sdk   toolchains
    apps        doc   framework  pkgs    scm      test  tools
    $ cd profile/
    $ ls
    demo  ivi  ivi-2.0  wayland

You can update latest revisions by just run 'repo sync'

    $ repo sync


### Upload your patch using repo (Optional) ###

If you just want to download and analysis Tizen codes, you can skip this section. But if you want to contribute your code to Tizen, the 'repo upload' command would be helpful.

To start patch work, you need to create branch on your local repository using repo.

    $ cd WORKING_DIRECTORY/test
    $ cd test                                   # 'test' is test repository for gerrit newbie (it could be removed later by Tizen team)
    $ repo start my-new-patch .    # create local branch
    $ vi code.cpp                           # make patch
    $ git add code.cpp
    $ git commit -a                         # commit patch into your local repository
    $ repo upload .                         # upload your commit into Tizen Gerrit
    Upload project test/ to remote branch master:
      branch test ( 1 commit, Thu Oct 11 00:09:53 2012 +0900):
             d9766b22 test
    to https://review.tizen.org/gerrit/ (y/N)? y
    Counting objects: 5, done.
    Delta compression using up to 4 threads.
    Compressing objects: 100% (2/2), done.
    Writing objects: 100% (3/3), 275 bytes, done.
    Total 3 (delta 1), reused 0 (delta 0)
    remote: Resolving deltas:   0% (0/1)
    remote: 
    remote: New Changes:
    remote:   http://review.tizen.org/gerrit/2211
    remote: 
    To ssh://jooncheol@gerrit.vlan223.tizen.org:29418/test
     * [new branch]      test -> refs/for/master
    
    ----------------------------------------------------------------------
    [OK    ] test/           test

NOTE: You may cannot complete by 401 Authorization error due to Tizen Gerrit Site's strict authentication policy. We can avoid this error by this. (or If Tizen team allow the read without login, this problem could be resolved. Most open source gerrit sites don't do.)

    $ echo "machine review.tizen.org login your-tizen-id password your-passwd" >> ~/.netrc

    NOTE3 - This issue was resolved by my patch for git-repo. Now, you can directly input your id/password for tizen-gerrit in console. Cheers! : https://gerrit.googlesource.com/git-repo/+/e98607248eec2b149d84efe944c12cbef419b82e

NOTE2: If you see this error: "Could not resolve hostname gerrit.vlan223.tizen.org: Name or service not known". Yes, you and I are not authorized person. T.T  But we can avoid this. (or If tizen team modify the https://review.tizen.org/gerrit/ssh_info, this problem will be resolved.)

    Editing /etc/hosts or editing ~/.ssh/config. I prefer to second option.
    $ vi ~/.ssh/config # and add below lines
    Host gerrit.vlan223.tizen.org
    Hostname review.tizen.org
    Port 29418
    User jooncheol   <= your tizen gerrit account

Access the Tizen Gerrit Code review site, you'll see your new uploaded patch. Add code reviewer. He'll review your patchset. If he approved and verified, your patch will be merged into Tizen !!!