## Boot partition
| *File* | *Description* |
| ------ | ------------- |
| usercfg.txt | Custom raspberry configuration, edit this and not config.txt. The bootstrap script creates a default usercfg.txt if you don't create it. |
| bootstrap.txt | Bootstrap file for myMPDos, examples are in folder [mympdos](https://github.com/jcorporation/myMPDos/tree/master/mympdos) |
| mpd.conf | Custom mpd.conf, the bootstrap script copies it to /etc/mpd.conf |
| mpd.replace | Can add, change and remove lines from default [mpd.conf](https://github.com/jcorporation/myMPDos/blob/master/mympdos/build/mympdos-base/mympdos-base-0.1.0/fs/etc/mympdos/templates/mympdos-mpd-stable.conf.tmpl): [example](https://github.com/jcorporation/myMPDos/blob/master/mympdos/mpd.replace) |