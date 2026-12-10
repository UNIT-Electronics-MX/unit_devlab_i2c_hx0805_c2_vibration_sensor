# DevLab I2C HX0805-C2 Vibration Sensor product reference source

MPN: **UE0144**

The chapters in `chapters/` are assembled in the order specified by `book.yml`. They use the product-specific resources under `hardware/`.

Run from the repository root with Pandoc and WeasyPrint or a supported Chrome/Chromium renderer.

```bash
./tools/product-reference/build.sh
```

The script writes Markdown, DOCX, HTML, and PDF files named `unit_product_reference_v_1_1_0_ue0144_devlab_i2c_hx0805_c2_vibration_sensor.*` under `build/product-reference/` by default. Pass a directory path as the first argument to change the output location.

The bundled previews in `assets/` come from the UE0144 hardware drawings and board views. Keep the exported Markdown with its generated `assets/` directory. See the [hardware guide](../../hardware/README.md) for source PDFs and CAD files.

## Figure sizes

Use these widths in chapter image attributes: board views up to 4.25 in, technical drawings 6.2 in, pinouts 5.4 in, block and protocol diagrams 6 in, connection guides 5.8 in, and software screenshots 2.6 in. Limit portrait board views to about 2.6 in high and preserve the original aspect ratio.

## Chapter pagination

Let subsections flow across pages. Reserve explicit page breaks for chapters or full-page figures that need a separate layout.
