A collection of js functions used in my projects

setBaseDir:
    Sets the global directory for the other functions to use

readJson:
    returns a parsed js object from the given json file, or returns a fallback

writeJson:
    writes a js object to the given json file, if it does not exist, can be created if force is enabled

listDir:
    lists all files in a given directory, if none are found, an empty list is returned, if there is an error, false is returned