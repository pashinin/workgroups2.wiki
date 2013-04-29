## New special buffers support

To add support for some special buffers you need to:

* Add `serialize`-`deserialize` functions in `workgroups-specialbufs.el`
* Add it to special variable `wg-special-buffer-serdes-functions` in `workgroups-variables.el`

        (defcustom wg-special-buffer-serdes-functions
        '(wg-serialize-Info-buffer
          wg-serialize-org-agenda-buffer
          wg-serialize-help-buffer
          wg-serialize-ielm-buffer
          wg-serialize-shell-buffer
          wg-serialize-eshell-buffer
          wg-serialize-term-buffer)
