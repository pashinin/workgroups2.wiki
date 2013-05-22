Modeline string `(wgName:~:-:**)` is created by function **wg-mode-line-string** in workgroups-functions.el

To customize braces: `[wgName:~:-:**]`

```
(setq
 wg-mode-line-decor-left-brace "["
 wg-mode-line-decor-right-brace "]")
```

To display only workgroup name: `[wgName]`

```
(setq wg-mode-line-only-name t)
```