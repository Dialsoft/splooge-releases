# Splooge release notes

> The client of the Splooge file sharing program, come back as a music player
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first.  Every version stays listed here, and the same notes are in the
program under Help > Release Notes.

## v0.7.0 (2026-12-28) The same everywhere

New
- Favorites, playlists and play counts are the same on all your linked machines,
  computers and phones.  Click a heart here, and it is there too as soon as the
  two see each other.  The newest change wins, deleted lists are deleted
  everywhere, and plays are added up.
- It works across folders and kinds of file: a song is recognized by its file, or
  by artist, title and album.  A song that is not on this machine keeps its place
  in the playlist and shows up when it arrives.
- What you have now is kept: the first time, the lists of all machines are put
  together.  To keep a machine to itself, turn this off in Preferences > My
  Machines > More.
- Needs version 0.7 on every computer, and 0.5 on the phone.

## v0.6.0 (2026-12-28) A real player

New
- The player is a real one now, at the top of the window: a display with a big
  glowing clock, the title, the cover, facts about the file and a spectrum.
  Next to it the Splooge bolt, always moving with the music.  Rather at the
  bottom?  Preferences > Look.
- The queue is always there, on the right.  Drag songs to another place, take
  them out with the X, save it all as a playlist.
- Light shows: Warp Speed, Neon City, Tunnel and Thunderstorm.  They move with
  the beat and take their colors from the cover.  Click the picture for the next
  one.  F11 puts them on the whole screen.
- A small player that stays in front of your other windows: Ctrl+W, and Ctrl+W
  again to come back.
- Favorites: click the heart next to a song, or press Ctrl+L.  They have their
  own list under Songs.
- Play a Mix Like This (right-click a song): a new queue of songs that go with
  it.  AutoDJ, above the queue, adds such songs when it runs out, so the music
  never ends.
- Lyrics, next to the queue: from the music file, from an .lrc or .txt file next
  to it, or from the free collection LRCLIB.  When they have times, the line that
  is sung lights up, and a click on a line goes there.
- The letter keys Z X C V B can work the player, with J, S, R and L.  Turn this on
  in Preferences > Behavior; typing then does not search by itself.
- New colors: Neon, Green Glass and Amber.
- Preferences for all of it: size of a mix, colors from the cover, another show
  with every song, and more.

Changed
- "Bolt" as the picture on the right became Warp Speed, because the bolt is in the
  player now.  The old picture is still in the list.
- The Preferences scroll when the window is small.

## v0.5.0 (2026-12-27) Find it by ear

New
- Forgot the name of a song?  Press the down arrow: every song starts playing the
  moment you reach it, at its first note.  Right jumps ahead in it.  Enter keeps
  it, Esc goes back to what was playing before, at the same place.
- Scan plays a few seconds of each song in the list, one after the other.  Press
  Enter or the space bar when you hear the right one.
- Just start typing, in any list: Splooge searches everything.  Artists and
  albums with these words are offered above the songs.  Esc ends the search.
- One row of big buttons: Songs, Artists, Albums, Genres, Folders, Playlists,
  Queue, Rip CDs (Ctrl+1 to Ctrl+8).  Each one opens where you left it.
- Artists, albums and folders have the whole left side.  Albums show their covers.
  Tab goes to that list and back, and the arrow keys work there too.
- The bolt has moved to the right, with the songs that come next below it.
- The big buttons are in the middle at the bottom, with the cover on the left.
  Click the cover to find the playing song in the list.
- F1 shows all keys on one page.
- Dragging the scroll bar shows the letter you are at.
- In Preferences: height of the lines, how long Scan plays, where a song starts
  when you listen through a list, and more.

Changed
- Letters now search, so four keys moved: Ctrl+J, Ctrl+I, Ctrl+M and Ctrl+S.
- Linked machines get each song once.

## v0.4.1 (2026-12-27) Counting right

Fixed
- "#" now counts the songs of a list: 1, 2, 3...  It used to show the track
  number, which started over with every album.  That has its own column, Track.
- A song that is in your folders several times is listed once, in its best
  quality.  "Duplicates" on the left shows all copies and where they are.
  Different versions (live, longer) are not treated as copies.
- Two albums with the same title, such as "Greatest Hits", are two albums.
- "House of Lords" and "House Of Lords", "&" and "and", with and without "The":
  one artist.  The number behind a name is always what a click shows.
- Compilations without an album artist stay together as one album.
- Songs that are only online in OneDrive get the right artist and album from
  folders named "Artist - Album".
- Songs are sorted by the artist you see; an album opens in track order.

New
- An artist's songs on compilations are listed under the artist too.
- Point at the number of songs to see what was left out, and which files cannot
  be played.  "Search All Songs" when you search inside a smaller list.

## v0.4.0 (2026-12-27) Baked hot

New
- The CD page is a show now.  Every drive has its disc, printed with the album's
  cover, spinning.  It lights up from the inside out exactly where the laser
  reads, with sparks, a glowing trail, and flames that grow with the speed.
  Damaged spots are marked in red where they are on the disc.
- The sound of the whole CD is drawn while it is read.
- Much more to see: the edition and label, which track and which pass, percent,
  time left, reading speed as a curve, megabytes, and damaged spots rescued.
- Your pile: CDs done out of how many, songs, hours of music, disk space, your
  pace, and how many hours are still to go.
- A wall of covers of all your CDs.  Click one to see its songs.
- "Animations" on the CD page turns the show off and leaves the numbers.

## v0.3.0 (2026-12-27) Rip your CDs

New
- Rip CDs, on the left or in the File menu.
  Automatic: put a CD in, and Splooge names it, rips it, saves it with its cover
  and ejects it.  Then the next one.  No clicks, and it works while minimized.
  Manual: see the CD first, correct names, leave out tracks, click Rip.
- Several CD drives work at the same time.
- Every track is read twice and compared.  Doubtful spots are read again and
  again; what stays doubtful is marked, so you know which CD to clean.
- FLAC (an exact copy, checked against the CD after writing) or MP3 up to 320.
- Names come from MusicBrainz.  CDs it does not know are ripped anyway and wait
  under "To check", together with names that are only a guess.  Naming one
  later renames its files too.
- Splooge remembers which CDs are done and gives them back at once.

## v0.2.0 (2026-12-26) My Machines

New
- All your music on all your computers.  Preferences > My Machines: turn on
  sharing, click Show a Code on one computer and type the code on the other.
  That is needed once.  From then on each one lists and plays the songs of the
  others, for as long as they are on and Splooge is open there.
- Splooge for Android (0.2.0) joins in too: scan the code with the phone.
- Only machines you linked yourself get in.  Everything between them is
  encrypted, and nothing goes through a server.  For now this works inside
  your own network, not from outside.
- Songs that are only in OneDrive's cloud are listed too, and Windows fetches
  them when they are played.
- A song that is on several machines is listed once (can be changed).
- "Open Splooge when Windows starts", small, so its music is always there.
- The installer lets Splooge through the Windows Firewall for your own network
  only.

## v0.1.2 (2026-12-25) Meet the band

New
- A page for every artist: their story and photo, buttons to their official
  website, Bandcamp, YouTube, concerts and more, and the whole discography
  with covers.  Albums you have are marked; click one to see its songs.
  Press I, or click "About the artist".
- Songs without a cover get the one of their album.  Your music files are not
  changed; an option also saves the cover next to the music.
- All of this is free and open: MusicBrainz, the Cover Art Archive and
  Wikipedia.  Only names of artists and albums are sent.  Preferences > Online
  turns it off.
- One click on a song now plays it.  Preferences > Behavior (or the View menu)
  goes back to two clicks.

Changed
- The scroll bar next to the songs is twice as wide and easier to see.
  Preferences > Look sets its width.

## v0.1.1 (2026-12-25) Tried on real Windows

Changed
- The first window fits on small screens.
- SPLOOGE.EXE --update installs a newer version without asking, for remote
  management tools.
- Every build is now tried on real Windows before it goes out: installing,
  playing, media keys, updating and uninstalling.

## v0.1.0 (2026-12-25) The bolt is back

New
- Splooge is now a music player.  The file sharing part (server, buddy list,
  chat, transfers) is not in it: it plays the music on your own computer.
- Written new in Rust: one small program file, no runtimes, no player from
  Windows needed.  Also works over Remote Desktop and on Windows Server.
- Plays MP3, MP2, FLAC, OGG Vorbis, WAV, AIFF, M4A/AAC, Apple Lossless, CAF
  and MKA.  Songs follow each other without a gap, or with a crossfade.
- The logo of 2001, redrawn: the ring shows how far the song is, the bolt
  jumps with the bass and the spectrum stands around it.  Click it for the
  cover, bars or wave.
- Music library: finds the songs in your folders, reads their tags, browses by
  artist, album, genre, folder or kind of file, and searches as you type.
- Queue, playlists (also opens and saves .m3u8), shuffle that plays every song
  once, repeat, most played, recently added, sleep timer.
- 10-band equalizer with presets, loudness leveling (ReplayGain), choice of
  sound output.  When a headset is unplugged, the music moves to what is left.
- From the old client: Jump To a File (J), Locate File, Open With Registered
  Player, the tips, Ctrl-P for Preferences, and the startup animation (in
  Help > About).
- Light, dark and "Splooge 2001" colors, all changes work at once.
- Installer and portable version, updates itself (asks first).

Not yet
- WMA and Opus files.
- Editing tags.
