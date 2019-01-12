Below are install notes from dkettmann@gmail.com that where posted to the Trunk-Player google mailing list [Original Message](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!topic/trunk-player/CR70pVzA6pk)

I am putting them here in hopes they can be edited as needed and become a good guide to installing Both trunk-recorder and trunk-player. Thanks agian Dan for posting.

***
I recommend you make a user or somehow do your work/installs in /home/radio.  The threadbare Trunk-Player docs are from an env that uses this and I had to correct a few, non-doc'd things in configs to work around this.  I'll paste examples from my system, which is /home/dan/, but you would be better if you can use /home/radio and adjust accordingly from spots where I paste or slip up and use /home/dan in this guide.

I used Linux 18.04 Bionic LTS

This is not athoratative.  These are the notes I typed up after about 20 hours over 3 days fighting to get it to work.  The hours went like thus:
1-4 Ok, rusty on my Linux, but there's some docs.  I can follow along and do as told.
5-8 These aren't docs.  I'm so alone and lost. Help! Nice people here. Docs don't tell me enough to even know how to ask for help.
9-12 Scatter brain, so many parts, what do they do, which do I need? Was about to throw out the window.
13-16 Starting to click, able to isolate issues to each part.
17-20 Magic starts to happen.  These people who wrote/understand this are gods.
21+ My few trusted end-users think I'm a god.

I'm sure there is a good amount of wrong in this guide(collection of notes), but maybe it helps nudge to a right.  I'm still kind of mystified by how it all works to the extent that I have it working (which is mostly). 

Flow
================
OP25/Gqrx-(gather ppm settings/confirm radio(s) work)
sets you up to run
Trunk Recorder-(tunes radios, records audio files and .json info file, will run script to import/encode all this to Player)
feeds
Trunk Player-(runs database of entries, runs webpage, runs backend socket servers to serve audio, does magic, and much more)



OP25:
================
It is helpful, but not required, to install OP25 (and Gqrx which I think comes with), to verify reception of the trunk. Crawl before you walk.  Gqrx in the Linux GUI can give you values for error correction and serves the SDR#/SDRSharp role to let you visually see the effect your settings (gain, ppm, etc) have on reception of the control channel.  Don't cheat with the AGC on Gqrx when measuring gain, because this is not an option for the rest of the programs. Adjust the slider, for me it was maxed gave me best dbFS on the GUI meter in top right of Gqrx when tuned to center of CC freq.

The path of my install ended up being
/home/dan/op25/op25/gr-op25_repeater/apps

You will need to massage the command line, lean on the guide here https://www.hagensieker.com/wordpress/2018/07/17/op25-for-dummies/

You'll end up with a op25start.sh file that kicks off the app.  Play around with it, find something that works, do a cp op25start.sh op25start.sh.working and try to improve it. If you can't improve it and end up breaking it, restore the working backup  

Your trunk.tsv will be key.  trunk.tsv should have only head and the active system.  dead weight = no work. if you post to ask for help with this post up your trunk.tsv, it will prob be helpful.  Mine is this, but formatting is bad so look online for better:

dan@Eugene:~/op25/op25/gr-op25_repeater/apps$ pwd
/home/dan/op25/op25/gr-op25_repeater/apps
dan@Eugene:~/op25/op25/gr-op25_repeater/apps$ cat trunk.tsv
"Sysname"       "Control Channel List"  "Offset"        "NAC"   "Modulation"    "TGID Tags File"        "Whitelist"     "Blacklist"     "Center Frequency"
"BPD"   853.875 0       "0x390" "C4FM"  "bpd.tsv"
dan@Eugene:~/op25/op25/gr-op25_repeater/apps$


If you are getting only a repeating message about the signal can't be off +1200 hz, that means you probably don't have the error correction part right.  Play with this like the guide says.  Read the startup output and make sure it passes the smell test.  

You should at the end have good voice coming out of the speakers. You will have confirmed the error correction of you radio(s).  If you are trying to tune more than one radio for multi-sdr system I found the best way is to only plug one in at a time.  I failed to find an argument to rx.py inside the script that allowed to specify which radio.


Trunk-Recorder:
================

Summary - This program will use your tuner(s) to record a big chuck of bandwidth and deploy little virtual radio processes to go through that data and pull the voice transmissions out, real-time.  Each child process chews up CPU and will be the biggest drain, when you set the number of them there are tradeoffs on CPU side.  

Main Install - 

You now should know the correct error setting for your radio(s) via Gqrx or experimenting with op25 above. Or you just knew somehow. Now make sure you have all dongles plugged in if you had to unplug any from the OP25 testing.  Use rtl_eeprom to verify radio(s) are seen. Use more of that command if you need further details on em like serials.  

The main config file is config.json.  The README will say to plug in the error correction by using the "error"= atrribute, but that requires math and I found a "ppm"= attribute that just takes the number you used in Gqrx/OP25.  Otherwise use the README mainly to setup.  

Mine, with two radios, ended up looking like:
dan@Eugene:~/trunk-build$ cat config.json
{
    "sources": [{
        "center": 852425000,
        "rate": 2400000,
        "ppm": -1.5,
        "gain": 300,
        "digitalRecorders": 12,
        "modulation": "qpsk",
        "driver": "osmosdr",
        "device": "rtl=0"
    }, {
        "center": 854925000,
        "rate": 2400000,
        "ppm": -2.5,
        "gain": 300,
        "digitalRecorders": 6,
        "modulation": "qpsk",
        "driver": "osmosdr",
        "device": "rtl=1"
        }],
    "systems": [{
        "control_channels": [853875000],
        "type": "p25",
        "shortName": "BPD",
        "uploadScript": "encode-local-sys-0.sh"
    }],
        "captureDir": "/home/dan/trunk-player/audio_files"

}

(note:Ignore the uploadScript for right now.  Take note and I'll remind you to put it in during next section. But for now it shouldn't be there and therefore there should also be no "," after the previous line.

Tips on config.json -
Getting the right frequencies is outside of the scope of this guide.  
Using RTL-SDR v3 dongles was able to do 2.4mbit no problems. = Bigger coverage.  
Note using ppm atrrib and not error as noted.  
My first dongle covers dead center of the voice channels so I gave it more recorders, the second overlaps a bit into voice so does some decodes, but mainly extends coverage in to the control channel. YMMV
I used osmosdr driver which is default but there is an option to use a diff one in case that's your cuppa.
You can use rtl=0,rtl=1 etc, or I think I was able to use rtl=AAAA,rtl=3333 which are the serials.
Can learn a lot going through rx.py.
Can learn a lot letting it start up and review the output from the startup.
Don't do the .tsv file with the talkgroups.  Trunk-Player won't use it. Skip all that. Critical for OP25, useless for Recorder.


Life seems to work better if you output the files in to /home/dan/trunk-player/audio_files/. Going off the github README I somehow installed my instance of Recorder in /home/dan/trunk-build.  That's okay.  There are not really many hooks between this program and Trunk-Player so Trunk Recorder can really just be anywhere.  What is key is where it puts its output files and that should be defined in the config.json as "captureDir": "/home/dan/trunk-player/audio_files" but to remind, hopefully yours is /home/radio, not /home/dan per the intro to this guide. I think you will need to do a mkdir /home/radio/trunk-player/audio_files to make the target directory since we haven't installed Trunk-Player yet.  

At the end of the day, right now what you want is you to be able to launch Trunk-Recorder, have it to latch on to control channel, and to spit out a .wav recording and .json in the captureDir. Learn to understand the mucho output, its telling you a lot.

(optional)An big help here is to install Samba, share out the captureDir on Linux, and map a Windows box to it.  From the windows box, monitor the directory, sorted with newest on top, and refresh as you run trunk-recorder.  You should see nice chunky .wav files being made.  Small files are bad and more than a few is indicator your not latching on right and a stick might be bad ppm.  Fall back to OP25 to check. Play the files and test as needed. Seeing the output directory real-time can help a lot when troubleshooting.  If your Linux is better you could prob do this without the mapping and leaning on Windows.


##############Additional sidenote if you are dropping back to this section to troubleshoot. Can skip on 1st read
#
If you get a little further in this guide and are troubleshooting further, then you already have the uploadScript installed in to config.json.  In this case, when the LAME encoder runs, it dumps some info on a graphic chart and under that will indicate how much ReplayGain it gave it.  If you get a lot of errors like the following, this is an indicator it tried to encode a silent file and even though it boosted it to the max, it got nothing.  You should get *very* few of these in a well running system.  Check ppms. Drop back a layer. This happening will present as entries on your site seem to not play, when in reality its a tiny file of silence.

Writing LAME Tag...done
ReplayGain: +64.8dB
WARNING: ReplayGain exceeds the -51dB to +51dB range. Such a result is too
         high to be stored in the header.
You passed in /home/dan/trunk-player/audio_files/BPD/2019/1/11/9277-1547250598_8.53125e+08
TalkGroup 9277

-----====> You want to see them end like this:

Writing LAME Tag...done
ReplayGain: +8.3dB
You passed in /home/dan/trunk-player/audio_files/BPD/2019/1/11/9108-1547250737_8.51662e+08
TalkGroup 9108
#
##################End Sidenote
If you are this far you should have Trunk-Recorder running and dumping nice, meaty .wav files in to /home/radio/trunk-player.  Each .wav file should have a matching .json file at this point.

Now the easy stuff is done (lol). Prepare for battle with Trunk-Player.

The start of this is easy and hard to mess up.  Start with the guide at https://trunk-player.readthedocs.io/en/latest/index.html and do the Install section completely.  

Namely, do the rerequistes, by pasting in the apt-get up top.  Get trunk-player itself per the guide via git.  Make the environment (you might read somewhere you can skip this, but don't if you're not-pro).  Realize that when you are in the environment your prompt changes but you're still at the regular prompt.  Its just there to remind the env is applied.  You don't need it for the previous stuff, but for running trunk-player its good. Copy the sample settings into the main folder.  Now might be a good time to point out that trunk_player is a deeper folder in trunk-player. Don't get them confused. So use the sample to build settings_local.py which will override the defaults in settings.py which hopefully you won't have to touch, but you might.

At the end of the install section of the trunk-player guide, you will have started up trunk-player with something like ./manage.py runserver 127.0.0.1 (or runserver 0.0.0.0:xxxx to run it on the network on port xxxx).  This probably isn't the final run command you'll use, but per the author its a good way to test the previous steps and it may end up working fine for you but probably won't.  But you should do it just to validate what you've done so far doesn't bomb out.  It won't have any files too serve up, as we haven't glued the recorder to player, but if this runs and you can browse to it, you're a rockstar so far.

Now it gets fuzzy/hard.  
=====================

So now the glue part.  I know one thing I did which was important to my mostly-sucess is the following:  Remember when we setup trunk *recorder* and its config.json back in part 1?  The attribute uploadScript was there but I asked you to ignore it.  That was because it wasn't installed yet.  It comes with trunk *player* so we didn't have it until now.  Now we need to take the sample script at /home/radio/trunk-player/utility/trunk-recoder/encode-local-sys-0.sh (note: its recoder, not recorder in the path) and move it in to the root of the trunk recorder directory, same directory as recorder program that you run, and same folder as config.json.  You might need to update the paths near the end to reflect your system.  Add the line like the example in part 1 of this guide to your config.json now since we said to ignore it before.

A moment to explain what this script does is helpful.  Everytime your little virtual radio inside of your runninng trunk_recorder program records a .wav and a .json, it is going to kick off this script which will:
-Convert the .wav to a .mp3 (has troubleshooting value in the part 1 sidebar section)
-Runs a process via trunk-player's ./manage.py add_transmission process that ingests the .json data in to the postgres database
-Deletes both the .wav and .json

Now back to the trunk-player battle.

When we last left off of the online trunk-player guide we had completed the installation section. Hopefully with a sucessful test of the ./manage.py runserver x.x.x.x(:xxxx)

Of the three settings to make in the next guide section (section Configuration), do #1 and #3. (These are the valid time zones https://en.wikipedia.org/wiki/List_of_tz_database_time_zones ).  Step #2 you can do if you plan on using Amazon S3 service to store you files.  If you are going this way, your path might be easier because this is the way the author does it and the program is more built for.  But I can't help much on that because I have a good connection and storage locally, and not wanting to get a monthly bill involved.  Someone storing locally has some more hurdles, as I did.

From here on is more suggestions than rules.  More braindump than guide.
====================================
So lets drop back just a bit and explain a bit of the situation.  Trunk-player is different modular parts working in concert to present the page to you.  It serves stuff from the postgres database, static stuff from the file structure, and farms out (or tries to) the serving of the mp3/audio files from different services that talk to each other via sockets.  Its gets very complicated.  And it is constantly being worked on and improved and adapted.  You will probably have to lean on community here.  The main thing I wish  had known is that there are different ways to serve up the different parts, and the program is quite happy to let you run all sorts competing ways to do it.  The biggest 1st mistake I made at this point was thinking that ./manage.py runserver 0.0.0.0:xxxx was the first step and I had to add on to that. In truth once you use that prove it out that part of it, you should stop using it (i think).  

At this point you need to decide if to follow the Configure-Local Audio Files section of the guide or the Supervisor section (which seems to be the newest, in development way to do it, but even less documentent).  The database and the configs and all do seem to be forgiving, so thus I think a lot of my DATABASE DROPs and ./managepy migrates were not needed.  This is another way to say if you start off doing the LAF section, but then think supervisor might work better, go for it.  It will probably be okay flexing one way after going another.

So at some point things just started clicking. You need to understand to some extent settings in /home/radio/trunk-player/trunk_player.nginx it serves up one of the parts.  I ended up going the supervisor way and am having success.  If you do this, need to be aware of the supervisor.conf file and the sample to work off of.  Mine looks like:

dan@Eugene:~/trunk-player/trunk_player$ cat supervisor.conf
# supervisor.conf
[group:trunkplayer]
programs=trunkplayer_asgi_daphne, trunkplayer_asgi_workers, trunkplayer_add_transmission_workers
priority=999

[program:trunkplayer_asgi_daphne]
user=dan
redirect_stderr=true
stdout_logfile=/home/dan/trunk-player/logs/daphne.log
directory=/home/dan/trunk-player
command=/home/dan/trunk-player/env/bin/daphne -u daphne trunk_player.asgi:channel_layer --port 7055 --bind 127.0.0.1

[program:trunkplayer_asgi_workers]
user=dan
redirect_stderr=true
stdout_logfile=/home/dan/trunk-player/logs/runworker_%(process_num)02d.log
command=/home/dan/trunk-player/env/bin/python /home/dan/trunk-player/manage.py runworker
process_name=asgi_worker%(process_num)s
stopasgroup=true
numprocs=4

[program:trunkplayer_add_transmission_workers]
user=dan
redirect_stderr=true
stdout_logfile=/home/dan/trunk-player/logs/add_transmission_worker_%(process_num)02d.log
command=/home/dan/trunk-player/env/bin/python /home/dan/trunk-player/manage.py add_transmission_worker
process_name=add_transmission_worker%(process_num)s
stopasgroup=true
numprocs=4

This spawns off 1 daphne, 4 asgi_workers, and 4 add_transmission workers.  I have little idea what these do but they put output in the /logs directory.  Once you've gone this direction you'll control these processes with:

sudo supervisorctl status
sudo supervisorctl start trunkplayer:
etc
etc

I see very little output from the add_transmission workers and I think it because I use that encode.sh script bolted on to trunk-recorder to do the add_transmission.


A smart, helpful person here whom you might be lucky to interact with is Rachel.  She gave me the tip that when everything is working right you should be able to directly access the audio files with something like this in a browser:
This will play: /audio_files/BPD/2019/1/11/9002-1547221849_8.533e+08.mp3
http://192.168.1.x/audio_files/BPD/2019/1/11/9002-1547221540_8.5135e+08.mp3

The download function on my site currently throws an error and fails, but using this URL construction can download this way for now.
Some more of my live configs and addl links
==============================================
-my scrubbed settings_local.py (note I ended up making a diff named database, yours will be diff if you correctly followed the guide)

dan@Eugene:~/trunk-player/trunk_player$ cat settings_local.py
# Local devel Settings
import os
BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
LOCAL_SETTINGS = True

DEBUG = True

ALLOWED_HOSTS = ['*']

# Make this unique, and don't share it with anybody.
# You can use http://www.miniwebtool.com/django-secret-key-generator/
# to create one.
SECRET_KEY = 'zzzzzzzzzzzzzzzzz'

# Added line to prevent CSRF verification errors with Django
SECURE_PROXY_SSL_HEADER = ()

# Name for site
SITE_TITLE = 'Police'
SITE_EMAIL = 'email@email'
DEFAULT_FROM_EMAIL='Trunk-Player WebSite <scanner-web-help@example.com>'

# Set this to the location of your audio files
AUDIO_URL_BASE = '/audio_files/'

# Allow TalkGroup access restrictions
ACCESS_TG_RESTRICT = False

TIME_ZONE = 'America/New_York'

# Postgres database setup
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'tplayer', # Database Name
        'USER': 'trunk_player_user', # Database User Name
        'PASSWORD': 'xxxxxxxx', # Database User Password
        'HOST': 'localhost',
        'PORT': '',
    }
}

==============================
- My trunk_player.nginx  Some paths changed.

dan@Eugene:~/trunk-player/trunk_player$ cat  trunk_player.nginx
# Sample nginx config file for trunk-player

# Enable upgrading of connection (and websocket proxying) depending on the
# presence of the upgrade field in the client request header
#map \$http_upgrade \$connection_upgrade {
#default upgrade;
#'' close;
#}

map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

# the upstream component nginx needs to connect to
upstream trunkplayer {
    # server unix:///path/to/your/mysite/mysite.sock; # for a file socket
    server 127.0.0.1:7055; # for a web port socket (we'll use this first)
}

server {
    listen         80 default_server;
    server_name    _
    charset     utf-8;

    client_max_body_size 75M;   # adjust to taste

    # audio_files
    location /audio_files  {
        alias /home/dan/trunk-player/audio_files;
    }

    location /static {
        alias /home/dan/trunk-player/static; # your Django project's static files - amend as required
    }

    location / {
        # Match PNG Icons
        location ~ /.*.png$ {
            root /home/dan/trunk-player/icons/;
        }
        # Pass request to the upstream alias
        proxy_pass http://trunkplayer;
        # Require http version 1.1 to allow for upgrade requests
        proxy_http_version 1.1;

        # We want proxy_buffering off for proxying to websockets.
        proxy_buffering off;

        # http://en.wikipedia.org/wiki/X-Forwarded-For
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # enable this if you use HTTPS:
        # proxy_set_header X-Forwarded-Proto https;

        # pass the Host: header from the client for the sake of redirects
        proxy_set_header Host $http_host;

        # We've set the Host header, so we don't need Nginx to muddle
        # about with redirects
        proxy_redirect off;

        # Depending on the request value, set the Upgrade and
        # connection headers
        proxy_set_header Upgrade $http_upgrade;

        proxy_set_header Connection $connection_upgrade;

        proxy_set_header X-Forwarded-Proto https;

    }
}


Addl Links (some notes)
=================================


OP25
========
https://www.qsl.net/kb9mwr/projects/dv/multi/Op25%20documentation%20April%202017.pdf
https://www.hagensieker.com/wordpress/2018/07/17/op25-for-dummies/
(notes)
---
lives in /home/dan/op25/op25/gr-op25_repeater/apps
op25start.sh is the run script
trunk.tsv should have only head and the active system.  dead weight = no work.

Recorder
========
https://groups.google.com/forum/#!forum/trunk-recorder
https://github.com/robotastic/trunk-recorder  (readme & wiki)
https://gitter.im/trunk-recorder/Lobby

Player
========
https://trunk-player.readthedocs.io/en/latest/index.html
https://github.com/ScanOC/trunk-player
https://groups.google.com/forum/#!forum/trunk-player
https://gist.github.com/dreinhold/48b7e47ed0f1da0afed49e9ec8563656
https://gitter.im/TrunkPlayer/Lobby
https://forums.radioreference.com/threads/trunk-recorder-trunk-player-op25-recording-web-interface.343294/

./manage.py --help (and subhelps)


(notes)
- To disable time limits go in to Django admin, Plans->Change Under member,  Set to 0
- To add scan list.  Django admin, Scan lists -> Change, add list, then Menu scan lists -> Change