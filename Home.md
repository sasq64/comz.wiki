

### Server

A server can handle multiple sessions. A session is identified using a magic
hash. Users can connect to a session using this hash. Users can list other
users in the session, and send messages to these users.

### Client

* Run client daemon in background in shell
* Look for `.someMagicFile` when ever a new directory is entered
* If found, use credentials inside to connect to shared session.
* User name is taken from git repo if available, otherwise system user name.
* Show number of incoming messages as a number in your prompt.
* Show number of active users in the prompt
* When pressing enter on empty line, read the next incoming message.
* alias commands to list users, messages and send message.

### Typical Use case

* Put `.someMagicFile` into your GitHub repo
* Now anyone working on the repo can see other people working on it, and send messages.

### Technical Requirements

Auto updating zsh prompt;

```
RPROMPT='[%D{%L:%M:%S %p}]'

TMOUT=1

TRAPALRM() {
    zle reset-prompt
}
```

Running code on empty line

```
my-accept-line () {
    # check if the buffer does not contain any words
    if [ ${#${(z)BUFFER}} -eq 0 ]; then
        # put newline so that the output does not start next
        # to the prompt
        echo
        ls
    fi
    # in any case run the `accept-line' widget
    zle accept-line
}
# create a widget from `my-accept-line' with the same name
zle -N my-accept-line
# rebind Enter, usually this is `^M'
bindkey '^M' my-accept-line
```
