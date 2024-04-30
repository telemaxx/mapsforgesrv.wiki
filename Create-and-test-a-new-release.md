Welcome to the mapsforgesrv wiki!

some notes about building the binaries.

* test and merge the open PRs via web
* in eclipse "remote" "fetch" than pull
* run gradle task "copyFatJar2jars_ready2use"
* unzip the resulting jar on linux in a temporary folder test
* chdir to "test/com/telemaxx/mapsforgesrv/
* enter "file *.class"
* check if filetype is java SE 11 or 8
