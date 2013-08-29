```lisp
(require 'workgroups2)
;; Change some settings
(workgroups-mode 1)        ; put this one at the bottom of .emacs
```

## Basic settings

```lisp
(setq wg-use-default-session-file nil)  ; autoload/autosave (turn off for "emacs --daemon")
(setq wg-prefix-key (kbd "C-c z"))                  ; Prefix key
(setq wg-default-session-file "~/.emacs_session")   ; Session file

;; Set your own keyboard shortcuts to reload/save/switch WG:
(global-set-key (kbd "<pause>")     'wg-reload-session)
(global-set-key (kbd "C-S-<pause>") 'wg-save-session)
(global-set-key (kbd "s-z")         'wg-switch-to-workgroup)
(global-set-key (kbd "s-/")         'wg-switch-to-previous-workgroup)
```