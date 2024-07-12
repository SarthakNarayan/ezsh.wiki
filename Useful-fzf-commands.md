## Useful `fzf` commands
* We can use either arrow keys or `CTRL + K` and `CTRL + J` to move up and down the selection.
* Search from all the files in the current directory: `fzf` or `CTRL + t`.
* History search: `CTRL + R`.
* We can use fzf autocompletion with any command by using `command **` and then **pressing tab**.
  * For example if we want to delete a file from a folder then `rm **` and then pressing tab will open up a fuzzy finder view. 
  * `cd **` into a particular directory.
  * `kill -9 **` to search for a particular process to kill.
* Another great use case of fzf is filtering logs. For example we can store the logs in a file `kubectl logs pod/<pod-name> > logs.txt`. We can now filter through it using `cat logs.txt | fzf`.
* Describing pods or finding logs in kubernetes:
  * `kubectl get pods | fzf | awk '{print $1}' | xargs -I {} kubectl describe pod {}` or `kubectl get pods | fzf | awk '{print $1}' | xargs -n 1 kubectl describe pod`
  * `kubectl get pods | fzf | awk '{print $1}' | xargs -I {} kubectl logs {}`