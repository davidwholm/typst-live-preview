# typst-live-preview

Inline SVG previews of Typst math and figures in Emacs, modelled on Org 10's
`org-latex-preview`.  Fragments are found with the Typst tree-sitter grammar,
compiled in one batch with the `typst` CLI, and shown over the source with
overlays.

- `typst-live-preview` previews or toggles at point, in the region, the
  section or the whole buffer (`C-c C-x C-l` is a good binding).
- `typst-live-preview-mode` makes previews interactive: the source shows
  while point is inside a fragment, edited fragments are regenerated, and a
  live preview follows edits through `typst watch`.
- `typst-live-preview-edit` edits a fragment in a buffer of its own.

## Requirements

Emacs 30.1 or later with tree-sitter, the Typst grammar, and the `typst`
executable.

## Where it works

Any major mode that runs a Typst tree-sitter parser over the whole buffer,
such as `typst-ts-mode`:

```elisp
(use-package typst-live-preview
  :hook (typst-ts-mode . typst-live-preview-mode)
  :config
  (add-hook 'typst-ts-mode-hook
            (lambda ()
              (setq-local typst-live-preview-main-file-function
                          #'typst-ts-compile-get-target-file))))
```

Other modes can hold Typst in parts of their buffers through a front end:
see "Front ends" in the commentary of `typst-live-preview.el`.  Org's front
end, `org-typst-preview`, lives in
[our Org fork](https://github.com/davidwholm/org-mode) (branch `typst`).

## Tests

```sh
emacs -Q --batch -L . -l test/typst-live-preview-tests.el -f ert-run-tests-batch-and-exit
```

Rendering tests need a graphical Emacs and are skipped or fail in batch.
