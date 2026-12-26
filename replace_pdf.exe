import argparse
from pathlib import Path
import fitz  # PyMuPDF

WINDOWS_FONTS_DIR = Path(r"C:\Windows\Fonts")

# Pemetaan nama font -> (Regular, Bold, Italic, Bold Italic)
FONT_MAP = {
    "arial": ("arial.ttf", "arialbd.ttf", "ariali.ttf", "arialbi.ttf"),
    "helvetica": ("arial.ttf", "arialbd.ttf", "ariali.ttf", "arialbi.ttf"),
    "times new roman": ("times.ttf", "timesbd.ttf", "timesi.ttf", "timesbi.ttf"),
    "times": ("times.ttf", "timesbd.ttf", "timesi.ttf", "timesbi.ttf"),
    "courier new": ("cour.ttf", "courbd.ttf", "couri.ttf", "courbi.ttf"),
    "courier": ("cour.ttf", "courbd.ttf", "couri.ttf", "courbi.ttf"),
    "calibri": ("calibri.ttf", "calibrib.ttf", "calibrii.ttf", "calibriz.ttf"),
    "cambria": ("cambria.ttc", "cambriab.ttf", "cambriai.ttf", "cambriaz.ttf"),
    "tahoma": ("tahoma.ttf", "tahomabd.ttf", "tahoma.ttf", "tahomabd.ttf"),
    "verdana": ("verdana.ttf", "verdanab.ttf", "verdanai.ttf", "verdanaz.ttf"),
    "georgia": ("georgia.ttf", "georgiab.ttf", "georgiai.ttf", "georgiaz.ttf"),
    "trebuchet ms": ("trebuc.ttf", "trebucbd.ttf", "trebucit.ttf", "trebucbi.ttf"),
    "bookman old style": ("BOOKOS.TTF", "BOOKOSB.TTF", "BOOKOSI.TTF", "BOOKOSBI.TTF"),
    # DejaVu Sans Family (varian spesifik wajib di atas "dejavu sans")
    "dejavu sans condensed": (
        "DejaVuSansCondensed.ttf",
        "DejaVuSansCondensed-Bold.ttf",
        "DejaVuSansCondensed-Oblique.ttf",
        "DejaVuSansCondensed-BoldOblique.ttf",
    ),
    "dejavu sans mono": (
        "DejaVuSansMono.ttf",
        "DejaVuSansMono-Bold.ttf",
        "DejaVuSansMono-Oblique.ttf",
        "DejaVuSansMono-BoldOblique.ttf",
    ),
    "dejavu sans light": (
        "DejaVuSans-ExtraLight.ttf",
        "DejaVuSans-ExtraLight.ttf",
        "DejaVuSans-ExtraLight.ttf",
        "DejaVuSans-ExtraLight.ttf",
    ),
    "dejavu sans": (
        "DejaVuSans.ttf",
        "DejaVuSans-Bold.ttf",
        "DejaVuSans-Oblique.ttf",
        "DejaVuSans-BoldOblique.ttf",
    ),
}


def resolve_font(family: str, bold: bool, italic: bool, alias: str = "custom_font"):
    """
    Mengembalikan (fontname, fontfile_path_or_None, label_info).
    Prioritas:
    1. Path langsung ke file .ttf/.otf/.ttc
    2. Pencarian di C:\\Windows\\Fonts berdasarkan FONT_MAP
    3. Fallback ke font Base-14 bawaan PDF
    """
    raw = family.strip()
    fam = raw.lower()

    direct = Path(raw)
    if direct.exists() and direct.suffix.lower() in (".ttf", ".otf", ".ttc"):
        return (alias, str(direct), f"TTF Direct: {direct.name}")

    idx = (1 if bold else 0) + (2 if italic else 0)
    for key, files in FONT_MAP.items():
        if key in fam:
            candidate = WINDOWS_FONTS_DIR / files[idx]
            if candidate.exists():
                return (alias, str(candidate), f"Windows Font: {candidate.name}")
            reg = WINDOWS_FONTS_DIR / files[0]
            if reg.exists():
                return (alias, str(reg), f"Windows Font (Regular fallback): {reg.name}")

    if "times" in fam:
        code = "tibi" if (bold and italic) else "tibo" if bold else "tiit" if italic else "tiro"
    elif "cour" in fam:
        code = "cobi" if (bold and italic) else "cobo" if bold else "coit" if italic else "cour"
    else:
        code = "hebi" if (bold and italic) else "hebo" if bold else "heit" if italic else "helv"

    return (code, None, f"Base-14 Fallback: {code}")


def parse_hex_color(hex_str: str) -> tuple:
    h = hex_str.strip().lstrip("#")
    if len(h) == 6:
        try:
            return (
                int(h[0:2], 16) / 255.0,
                int(h[2:4], 16) / 255.0,
                int(h[4:6], 16) / 255.0,
            )
        except ValueError:
            pass
    return (0.0, 0.0, 0.0)


def measure_text(text: str, fontname: str, fontfile: str, fontsize: float) -> float:
    if fontfile:
        return fitz.Font(fontfile=fontfile).text_length(text, fontsize=fontsize)
    return fitz.get_text_length(text, fontname=fontname, fontsize=fontsize)


def apply_replacements_on_page(
    page,
    old_text: str,
    new_text: str,
    fontname: str,
    fontfile: str,
    fixed_size: float,
    underline: bool,
    color: tuple,
) -> int:
    matches = page.search_for(old_text)
    if not matches:
        return 0

    for rect in matches:
        page.add_redact_annot(rect, fill=(1, 1, 1))
    page.apply_redactions()

    if fontfile:
        page.insert_font(fontname=fontname, fontfile=fontfile)

    count = 0
    for rect in matches:
        box = fitz.Rect(rect)
        box.x1 = max(box.x1, box.x0 + 1)

        if fixed_size > 0:
            fontsize = fixed_size
        else:
            fontsize = max(5.0, min(11.0, rect.height * 0.82))
            while (
                fontsize > 4.5
                and measure_text(new_text, fontname, fontfile, fontsize)
                > max(1, box.width - 1)
            ):
                fontsize -= 0.25

        baseline_y = rect.y1 - max(0.8, rect.height * 0.18)
        kwargs = dict(
            fontname=fontname,
            fontsize=fontsize,
            color=color,
            overlay=True,
        )
        if fontfile:
            kwargs["fontfile"] = fontfile

        page.insert_text((box.x0, baseline_y), new_text, **kwargs)

        if underline:
            text_width = measure_text(new_text, fontname, fontfile, fontsize)
            line_y = baseline_y + max(0.9, fontsize * 0.14)
            line_width = max(0.5, fontsize * 0.06)
            page.draw_line(
                (box.x0, line_y),
                (box.x0 + text_width, line_y),
                color=color,
                width=line_width,
            )

        count += 1

    return count


def replace_pdf(
    src: Path,
    dst: Path,
    old_name: str,
    new_name: str,
    name_font: tuple,
    fixed_size: float,
    underline: bool,
    color: tuple,
    old_nip: str,
    new_nip: str,
    nip_font: tuple,
):
    doc = fitz.open(src)
    if doc.is_encrypted:
        doc.close()
        raise RuntimeError("PDF terenkripsi/password-protected")

    total_name = 0
    total_nip = 0

    for page in doc:
        total_name += apply_replacements_on_page(
            page=page,
            old_text=old_name,
            new_text=new_name,
            fontname=name_font[0],
            fontfile=name_font[1],
            fixed_size=fixed_size,
            underline=underline,
            color=color,
        )
        if old_nip and new_nip:
            total_nip += apply_replacements_on_page(
                page=page,
                old_text=old_nip,
                new_text=new_nip,
                fontname=nip_font[0],
                fontfile=nip_font[1],
                fixed_size=fixed_size,
                underline=False,  # NIP tanpa underline
                color=color,
            )

    if total_name == 0 and total_nip == 0:
        doc.close()
        return 0, 0

    dst.parent.mkdir(parents=True, exist_ok=True)
    doc.save(dst, garbage=4, deflate=True)
    doc.close()
    return total_name, total_nip


def main():
    parser = argparse.ArgumentParser(
        description="Ganti nama wali kelas dan NIP di dalam file PDF dengan pengaturan font."
    )
    parser.add_argument("input_dir")
    parser.add_argument("output_dir")
    parser.add_argument("old_name")
    parser.add_argument("new_name")
    parser.add_argument("--font", default="Arial")
    parser.add_argument("--size", type=float, default=0.0)
    parser.add_argument("--bold", type=int, default=0)
    parser.add_argument("--italic", type=int, default=0)
    parser.add_argument("--underline", type=int, default=0)
    parser.add_argument("--color", default="#000000")
    parser.add_argument("--old-nip", default="")
    parser.add_argument("--new-nip", default="")

    args = parser.parse_args()

    input_dir = Path(args.input_dir)
    output_dir = Path(args.output_dir)
    old_name = args.old_name
    new_name = args.new_name
    old_nip = args.old_nip.strip()
    new_nip = args.new_nip.strip()

    if not input_dir.exists():
        print(f"ERROR: Folder input tidak ditemukan: {input_dir}")
        return 2
    if not old_name.strip() or not new_name.strip():
        print("ERROR: Nama lama dan nama baru wajib diisi.")
        return 2

    name_font = resolve_font(args.font, bool(args.bold), bool(args.italic), alias="font_nama")
    nip_font = resolve_font(args.font, False, False, alias="font_nip")
    color_rgb = parse_hex_color(args.color)

    files = sorted(input_dir.glob("*.pdf"))
    if not files:
        print("Tidak ada file PDF di folder INPUT.")
        return 0

    output_dir.mkdir(parents=True, exist_ok=True)
    success = not_found = failed = 0
    report = [
        f"FONT NAMA: {args.font} -> {name_font[2]}",
        f"FONT NIP : {args.font} -> {nip_font[2]} (Regular, tanpa underline)",
        f"UKURAN   : {'Otomatis' if args.size <= 0 else args.size} | BOLD: {bool(args.bold)} | ITALIC: {bool(args.italic)} | UNDERLINE: {bool(args.underline)}",
        "",
        "NAMA FILE\tSTATUS\tGANTI NAMA\tGANTI NIP",
    ]

    for src in files:
        dst = output_dir / src.name
        try:
            c_name, c_nip = replace_pdf(
                src=src,
                dst=dst,
                old_name=old_name,
                new_name=new_name,
                name_font=name_font,
                fixed_size=args.size,
                underline=bool(args.underline),
                color=color_rgb,
                old_nip=old_nip,
                new_nip=new_nip,
                nip_font=nip_font,
            )
            if c_name or c_nip:
                success += 1
                report.append(f"{src.name}\tBERHASIL\t{c_name}\t{c_nip}")
            else:
                not_found += 1
                report.append(f"{src.name}\tTEKS TIDAK DITEMUKAN\t0\t0")
        except Exception as exc:
            failed += 1
            report.append(f"{src.name}\tGAGAL: {exc}\t0\t0")

    (output_dir / "LAPORAN_PENGGANTIAN.txt").write_text("\n".join(report), encoding="utf-8")
    print(f"SELESAI|{len(files)}|{success}|{not_found}|{failed}|{output_dir}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())