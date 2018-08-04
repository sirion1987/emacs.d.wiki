For **emacs-nox** you must install `exec-path-from-shell` and add this snippet:

```
(setq exec-path-from-shell-variables '("PATH"))
  (exec-path-from-shell-initialize)
```

For **emacs**

```
(defun set-exec-path-from-shell-PATH ()
  (let ((path-from-shell (shell-command-to-string "$SHELL -c 'echo $PATH'")))
    (setenv "PATH" path-from-shell)
    (setq exec-path (split-string path-from-shell path-separator))))
(when window-system (set-exec-path-from-shell-PATH))
```

https://stackoverflow.com/questions/51686173/emacsclient-searching-for-program-no-such-file-or-directory-ruby
