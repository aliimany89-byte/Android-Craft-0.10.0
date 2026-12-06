import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

const bw = 800.0, bh = 1000.0;
const accent = Color(0xFF2F6FDE);
const pal = <int?>[null, 0xFF000000, 0xFFFFFFFF, 0xFF808080, 0xFFE53935, 0xFFFB8C00, 0xFFFDD835, 0xFF43A047, 0xFF00ACC1, 0xFF1E88E5, 0xFF8E24AA, 0xFFD81B60, 0xFF6D4C41, 0xFF4FC3F7];
final tools = <String, IconData>{
  'select': Icons.near_me,
  'direct': Icons.call_made,
  'pen': Icons.edit,
  'rect': Icons.crop_square,
  'ellipse': Icons.circle_outlined,
  'line': Icons.horizontal_rule,
  'hand': Icons.pan_tool,
};
const toolName = {
  'select': 'Selection Tool',
  'direct': 'Direct Selection Tool',
  'pen': 'Pen Tool',
  'rect': 'Rectangle Tool',
  'ellipse': 'Ellipse Tool',
  'line': 'Line Segment Tool',
  'hand': 'Hand Tool',
};
const dockNames = ['Color', 'Stroke', 'Layers', 'Properties'];

void main() => runApp(MaterialApp(
    debugShowCheckedModeBanner: false,
    theme: ThemeData.dark(useMaterial3: true),
    home: const Editor()));

class A {
  double x, y, hx, hy;
  A(this.x, this.y, [this.hx = 0, this.hy = 0]);
  A c() => A(x, y, hx, hy);
}

class Obj {
  String kind, name;
  Offset a, b;
  List<A> pts;
  bool closed, vis;
  int? fill, stroke;
  double w;
  Obj(this.kind, this.name,
      {this.a = Offset.zero, this.b = Offset.zero, List<A>? pts, this.closed = false, this.vis = true, this.fill, this.stroke, this.w = 2})
      : pts = pts ?? [];

  Obj c() => Obj(kind, name, a: a, b: b, pts: pts.map((e) => e.c()).toList(), closed: closed, vis: vis, fill: fill, stroke: stroke, w: w);

  static void _seg(Path p, A s, A e) => p.cubicTo(s.x + s.hx, s.y + s.hy, e.x - e.hx, e.y - e.hy, e.x, e.y);

  Path path() {
    final p = Path();
    if (kind == 'rect') {
      p.addRect(Rect.fromPoints(a, b));
    } else if (kind == 'ellipse') {
      p.addOval(Rect.fromPoints(a, b));
    } else if (kind == 'line') {
      p.moveTo(a.dx, a.dy);
      p.lineTo(b.dx, b.dy);
    } else if (pts.isNotEmpty) {
      p.moveTo(pts[0].x, pts[0].y);
      for (var i = 1; i < pts.length; i++) {
        _seg(p, pts[i - 1], pts[i]);
      }
      if (closed && pts.length > 1) {
        _seg(p, pts.last, pts[0]);
        p.close();
      }
    }
    return p;
  }

  String svg() {
    String col(int? v) => v == null ? 'none' : '#' + (v & 0xFFFFFF).toRadixString(16).padLeft(6, '0');
    final st = 'fill="' + col(fill) + '" stroke="' + col(stroke) + '" stroke-width="$w"';
    final r = Rect.fromPoints(a, b);
    if (kind == 'rect') return '<rect x="${r.left}" y="${r.top}" width="${r.width}" height="${r.height}" $st/>';
    if (kind == 'ellipse') return '<ellipse cx="${r.center.dx}" cy="${r.center.dy}" rx="${r.width / 2}" ry="${r.height / 2}" $st/>';
    if (kind == 'line') return '<line x1="${a.dx}" y1="${a.dy}" x2="${b.dx}" y2="${b.dy}" $st stroke-linecap="round"/>';
    if (pts.isEmpty) return '';
    String cu(A s, A e) => ' C${s.x + s.hx} ${s.y + s.hy} ${e.x - e.hx} ${e.y - e.hy} ${e.x} ${e.y}';
    var dd = 'M${pts[0].x} ${pts[0].y}';
    for (var i = 1; i < pts.length; i++) {
      dd += cu(pts[i - 1], pts[i]);
    }
    if (closed && pts.length > 1) dd += cu(pts.last, pts[0]) + ' Z';
    return '<path d="$dd" $st stroke-linejoin="round"/>';
  }
}

class Painter extends CustomPainter {
  final List<Obj> objs;
  final Obj? tmp, sel;
  final double z;
  final Offset off;
  Painter(this.objs, this.tmp, this.sel, this.z, this.off);

  @override
  void paint(Canvas c, Size s) {
    c.translate(off.dx, off.dy);
    c.scale(z);
    final board = Rect.fromLTWH(0, 0, bw, bh);
    c.drawRect(board.shift(const Offset(4, 4)), Paint()..color = const Color(0x55000000));
    c.drawRect(board, Paint()..color = Colors.white);
    final label = TextPainter(
        text: TextSpan(text: 'Artboard 1', style: TextStyle(color: const Color(0xFFBDBDBD), fontSize: 11 / z)),
        textDirection: TextDirection.ltr)
      ..layout();
    label.paint(c, Offset(0, -16 / z));
    for (final o in [...objs, if (tmp != null) tmp!]) {
      if (!o.vis) continue;
      final p = o.path();
      if (o.fill != null) c.drawPath(p, Paint()..color = Color(o.fill!));
      if (o.stroke != null) {
        c.drawPath(
            p,
            Paint()
              ..color = Color(o.stroke!)
              ..style = PaintingStyle.stroke
              ..strokeWidth = o.w
              ..strokeJoin = StrokeJoin.round
              ..strokeCap = StrokeCap.round);
      }
    }
    final s0 = sel;
    if (s0 != null && s0.vis) {
      final ln = Paint()
        ..color = accent
        ..style = PaintingStyle.stroke
        ..strokeWidth = 1 / z;
      c.drawRect(s0.path().getBounds(), ln);
      final k = 4 / z;
      for (final a in s0.pts) {
        final o = Offset(a.x, a.y);
        if (a.hx != 0 || a.hy != 0) {
          final h1 = o + Offset(a.hx, a.hy), h2 = o - Offset(a.hx, a.hy);
          c.drawLine(h2, h1, ln);
          c.drawCircle(h1, k, ln);
          c.drawCircle(h2, k, ln);
        }
        final r = Rect.fromCenter(center: o, width: 2 * k, height: 2 * k);
        c.drawRect(r, Paint()..color = Colors.white);
        c.drawRect(r, ln);
      }
    }
  }

  @override
  bool shouldRepaint(covariant CustomPainter old) => true;
}

class Ruler extends CustomPainter {
  final bool horiz;
  final double z, o;
  Ruler(this.horiz, this.z, this.o);

  @override
  void paint(Canvas c, Size s) {
    c.clipRect(Offset.zero & s);
    c.drawRect(Offset.zero & s, Paint()..color = const Color(0xFF2B2B2B));
    const steps = [10.0, 25.0, 50.0, 100.0, 250.0, 500.0, 1000.0];
    final step = steps.firstWhere((v) => v * z >= 50, orElse: () => 1000.0);
    final len = horiz ? s.width : s.height;
    final p = Paint()
      ..color = const Color(0xFF8A8A8A)
      ..strokeWidth = 1;
    for (var i = (-o / z / step).floor(); i <= ((len - o) / z / step).ceil(); i++) {
      final v = o + i * step * z;
      final tp = TextPainter(
          text: TextSpan(text: '${(i * step).round()}', style: const TextStyle(fontSize: 9, color: Color(0xFFAAAAAA))),
          textDirection: TextDirection.ltr)
        ..layout();
      if (horiz) {
        c.drawLine(Offset(v, 6), Offset(v, s.height), p);
        tp.paint(c, Offset(v + 2, 0));
      } else {
        c.drawLine(Offset(6, v), Offset(s.width, v), p);
        tp.paint(c, Offset(0, v + 2));
      }
    }
  }

  @override
  bool shouldRepaint(covariant CustomPainter old) => true;
}

class Editor extends StatefulWidget {
  const Editor({super.key});
  @override
  State<Editor> createState() => _EditorState();
}

class _EditorState extends State<Editor> {
  List<Obj> objs = [];
  final undo = <List<Obj>>[], redo = <List<Obj>>[];
  final ptrs = <int, Offset>{};
  String tool = 'pen';
  int? fill = 0xFF4FC3F7, stroke = 0xFF000000;
  double w = 2, zoom = 0.38, pz = 1, pd = 1;
  Offset off = const Offset(10, 26), po = Offset.zero, pf = Offset.zero;
  bool editFill = true, active = false, drag = false, pushed = false, dockOpen = true;
  Obj? sel, tmp, cur;
  A? dA;
  int mode = 0, n = 0, dock = 0;

  Offset d(Offset p) => (p - off) / zoom;
  List<Obj> snap() => objs.map((o) => o.c()).toList();

  void push() {
    undo.add(snap());
    if (undo.length > 60) undo.removeAt(0);
    redo.clear();
  }

  void doUndo() => setState(() {
        redo.add(snap());
        objs = undo.removeLast();
        sel = cur = tmp = null;
      });

  void doRedo() => setState(() {
        undo.add(snap());
        objs = redo.removeLast();
        sel = cur = tmp = null;
      });

  void pick(Offset p) {
    sel = null;
    for (final o in objs.reversed) {
      if (o.vis && o.path().getBounds().inflate(10 / zoom).contains(p)) {
        sel = o;
        break;
      }
    }
    drag = sel != null;
    pushed = false;
  }

  void shift(Obj o, Offset dl) {
    o.a += dl;
    o.b += dl;
    for (final p in o.pts) {
      p.x += dl.dx;
      p.y += dl.dy;
    }
  }

  void mv(Obj o, int dir) {
    final i = objs.indexOf(o), j = i + dir;
    if (i < 0 || j < 0 || j >= objs.length) return;
    objs.removeAt(i);
    objs.insert(j, o);
  }

  void dup() {
    final s = sel;
    if (s == null) return;
    push();
    final c = s.c();
    c.name = s.name + ' copy';
    shift(c, const Offset(20, 20));
    setState(() {
      objs.add(c);
      sel = c;
    });
  }

  void del() {
    final s = sel;
    if (s == null) return;
    push();
    setState(() {
      objs.remove(s);
      sel = null;
      cur = null;
    });
  }

  void fit() {
    final cw = MediaQuery.of(context).size.width - 76;
    setState(() {
      zoom = (cw / (bw + 40)).clamp(0.15, 10.0).toDouble();
      off = Offset(20 * zoom, 28);
    });
  }

  void down(PointerDownEvent e) {
    ptrs[e.pointer] = e.localPosition;
    if (ptrs.length == 2) {
      final v = ptrs.values.toList();
      final dist = (v[0] - v[1]).distance;
      pz = zoom;
      po = off;
      pf = (v[0] + v[1]) / 2;
      pd = dist < 1.0 ? 1.0 : dist;
      tmp = null;
      active = false;
      drag = false;
      dA = null;
      setState(() {});
      return;
    }
    if (ptrs.length > 2) return;
    final p = d(e.localPosition);
    active = true;
    dA = null;
    drag = false;
    setState(() {
      switch (tool) {
        case 'rect':
        case 'ellipse':
        case 'line':
          tmp = Obj(tool, '', a: p, b: p, fill: tool == 'line' ? null : fill, stroke: stroke, w: w);
          break;
        case 'pen':
          {
            final c0 = cur;
            if (c0 != null && c0.pts.length > 2 && (p - Offset(c0.pts[0].x, c0.pts[0].y)).distance < 14 / zoom) {
              c0.closed = true;
              cur = null;
            } else {
              if (c0 == null) {
                push();
                cur = Obj('path', 'Path ${++n}', fill: fill, stroke: stroke, w: w);
                objs.add(cur!);
              }
              cur!.pts.add(A(p.dx, p.dy));
            }
            sel = cur ?? sel;
            break;
          }
        case 'select':
          pick(p);
          break;
        case 'direct':
          {
            final s = sel;
            if (s != null && s.kind == 'path') {
              final r = 16 / zoom;
              for (final a in s.pts) {
                final o = Offset(a.x, a.y), h = Offset(a.hx, a.hy);
                if ((p - o).distance < r) {
                  dA = a;
                  mode = 0;
                } else if (h != Offset.zero && (p - (o + h)).distance < r) {
                  dA = a;
                  mode = 1;
                } else if (h != Offset.zero && (p - (o - h)).distance < r) {
                  dA = a;
                  mode = 2;
                }
                if (dA != null) break;
              }
            }
            if (dA == null) {
              pick(p);
            } else {
              pushed = false;
            }
            break;
          }
      }
    });
  }

  void move(PointerMoveEvent e) {
    if (!ptrs.containsKey(e.pointer)) return;
    ptrs[e.pointer] = e.localPosition;
    if (ptrs.length == 2) {
      final v = ptrs.values.toList();
      final f = (v[0] + v[1]) / 2, dist = (v[0] - v[1]).distance;
      setState(() {
        zoom = (pz * dist / pd).clamp(0.15, 10.0).toDouble();
        off = f - (pf - po) / pz * zoom;
      });
      return;
    }
    if (!active) return;
    final p = d(e.localPosition), dl = e.localDelta / zoom;
    setState(() {
      switch (tool) {
        case 'hand':
          off += e.localDelta;
          break;
        case 'rect':
        case 'ellipse':
        case 'line':
          tmp?.b = p;
          break;
        case 'pen':
          {
            final c0 = cur;
            if (c0 != null && c0.pts.isNotEmpty) {
              final a = c0.pts.last;
              if ((p - Offset(a.x, a.y)).distance > 4 / zoom) {
                a.hx = p.dx - a.x;
                a.hy = p.dy - a.y;
              }
            }
            break;
          }
        case 'select':
        case 'direct':
          {
            final s = sel;
            if (s == null) break;
            final a = dA;
            if (a != null) {
              if (!pushed) {
                push();
                pushed = true;
              }
              if (mode == 0) {
                a.x += dl.dx;
                a.y += dl.dy;
              } else if (mode == 1) {
                a.hx = p.dx - a.x;
                a.hy = p.dy - a.y;
              } else {
                a.hx = a.x - p.dx;
                a.hy = a.y - p.dy;
              }
            } else if (drag) {
              if (!pushed) {
                push();
                pushed = true;
              }
              shift(s, dl);
            }
            break;
          }
      }
    });
  }

  void up(PointerEvent e) {
    ptrs.remove(e.pointer);
    final t = tmp;
    if (t != null && (t.b - t.a).distance > 3) {
      push();
      t.name = '${t.kind} ${++n}';
      objs.add(t);
      sel = t;
    }
    setState(() {
      tmp = null;
      active = false;
      drag = false;
      dA = null;
    });
  }

  void setTool(String t) => setState(() {
        tool = t;
        cur = null;
      });

  void setColor(int? c, {bool undoable = true}) => setState(() {
        final s = sel;
        if (undoable && s != null) push();
        if (editFill) {
          fill = c;
          s?.fill = c;
        } else {
          stroke = c;
          s?.stroke = c;
        }
      });

  String svg() {
    final body = objs.where((o) => o.vis).map((o) => o.svg()).join('\n');
    return '<svg xmlns="http://www.w3.org/2000/svg" width="800" height="1000" viewBox="0 0 800 1000">\n<rect width="800" height="1000" fill="#ffffff"/>\n$body\n</svg>';
  }

  void copySvg() {
    Clipboard.setData(ClipboardData(text: svg()));
    ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('SVG copied to clipboard')));
  }

  Widget sw(int? c, bool ring, bool on) {
    final col = c == null ? Colors.red : Color(c);
    return Container(
      padding: const EdgeInsets.all(2),
      decoration: BoxDecoration(border: Border.all(color: on ? accent : Colors.transparent, width: 1.5)),
      child: Container(
        width: 24,
        height: 24,
        decoration: BoxDecoration(
            color: ring ? const Color(0xFF323232) : (c == null ? Colors.white : col),
            border: Border.all(color: ring ? col : Colors.white38, width: ring ? 6.0 : 1.0)),
        child: c == null && !ring ? const Icon(Icons.close, size: 18, color: Colors.red) : null,
      ),
    );
  }

  Widget swatches() => Center(
        child: SizedBox(
          width: 44,
          height: 48,
          child: Stack(children: [
            Positioned(
                left: 14,
                top: 14,
                child: GestureDetector(onTap: () => setState(() => editFill = false), child: sw(stroke, true, !editFill))),
            Positioned(
                left: 2,
                top: 2,
                child: GestureDetector(onTap: () => setState(() => editFill = true), child: sw(fill, false, editFill))),
          ]),
        ),
      );

  Widget swatch(int? c) => GestureDetector(
        onTap: () => setColor(c),
        child: Container(
          width: 28,
          height: 28,
          margin: const EdgeInsets.only(right: 6),
          decoration: BoxDecoration(color: c == null ? null : Color(c), border: Border.all(color: Colors.white54)),
          child: c == null ? const Icon(Icons.block, size: 18, color: Colors.red) : null,
        ),
      );

  Widget toolbar() => Container(
        width: 52,
        color: const Color(0xFF323232),
        child: ListView(padding: const EdgeInsets.symmetric(vertical: 6), children: [
          for (final t in tools.entries)
            Tooltip(
              message: toolName[t.key]!,
              child: GestureDetector(
                onTap: () => setTool(t.key),
                child: Container(
                  height: 42,
                  margin: const EdgeInsets.fromLTRB(6, 2, 6, 2),
                  decoration: BoxDecoration(color: tool == t.key ? accent : null, borderRadius: BorderRadius.circular(4)),
                  child: Icon(t.value, size: 22, color: tool == t.key ? Colors.white : Colors.white70),
                ),
              ),
            ),
          const Divider(height: 14),
          swatches(),
          const Divider(height: 14),
          IconButton(
              icon: const Icon(Icons.zoom_in, size: 22),
              onPressed: () => setState(() => zoom = (zoom * 1.25).clamp(0.15, 10.0).toDouble())),
          IconButton(
              icon: const Icon(Icons.zoom_out, size: 22),
              onPressed: () => setState(() => zoom = (zoom / 1.25).clamp(0.15, 10.0).toDouble())),
        ]),
      );

  Widget colorTab() {
    final v = (editFill ? fill : stroke) ?? 0xFF000000;
    Widget sl(String l, int sh, Color col) => SizedBox(
          height: 32,
          child: Row(children: [
            SizedBox(width: 14, child: Text(l, style: const TextStyle(fontSize: 11))),
            Expanded(
                child: Slider(
                    activeColor: col,
                    value: ((v >> sh) & 255).toDouble(),
                    min: 0,
                    max: 255,
                    onChangeStart: (_) {
                      if (sel != null) push();
                    },
                    onChanged: (x) => setColor((v & ~(255 << sh)) | (x.round() << sh) | 0xFF000000, undoable: false))),
            SizedBox(width: 28, child: Text('${(v >> sh) & 255}', style: const TextStyle(fontSize: 11))),
          ]),
        );
    return Padding(
        padding: const EdgeInsets.fromLTRB(10, 4, 10, 4),
        child: Column(children: [
          sl('R', 16, Colors.red),
          sl('G', 8, Colors.green),
          sl('B', 0, Colors.blue),
          const SizedBox(height: 4),
          SizedBox(height: 34, child: ListView(scrollDirection: Axis.horizontal, children: [for (final c in pal) swatch(c)])),
        ]));
  }

  Widget strokeTab() => Padding(
        padding: const EdgeInsets.all(10),
        child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
          Row(children: [
            const Text('Weight', style: TextStyle(fontSize: 12)),
            Expanded(
                child: Slider(
                    value: w,
                    min: 0.5,
                    max: 40,
                    onChangeStart: (_) {
                      if (sel != null) push();
                    },
                    onChanged: (v) => setState(() {
                          w = v;
                          sel?.w = v;
                        }))),
            SizedBox(width: 48, child: Text(w.toStringAsFixed(1) + ' pt', style: const TextStyle(fontSize: 12))),
          ]),
          Wrap(spacing: 6, children: [
            for (final x in [1.0, 2.0, 4.0, 8.0, 16.0])
              ActionChip(
                  label: Text('${x.toInt()} pt'),
                  onPressed: () => setState(() {
                        if (sel != null) push();
                        w = x;
                        sel?.w = x;
                      })),
          ]),
        ]),
      );

  Widget layersTab() {
    void act(VoidCallback f) {
      push();
      setState(f);
    }

    if (objs.isEmpty) {
      return const Center(child: Text('No layers yet. Draw something.', style: TextStyle(color: Colors.white54)));
    }
    return ListView(children: [
      for (final o in objs.reversed)
        ListTile(
          dense: true,
          visualDensity: VisualDensity.compact,
          tileColor: o == sel ? const Color(0xFF2F4F7F) : null,
          onTap: () => setState(() => sel = o),
          leading: IconButton(
              icon: Icon(o.vis ? Icons.visibility : Icons.visibility_off, size: 18),
              onPressed: () => act(() => o.vis = !o.vis)),
          title: Text(o.name, style: const TextStyle(fontSize: 13)),
          trailing: Row(mainAxisSize: MainAxisSize.min, children: [
            IconButton(icon: const Icon(Icons.arrow_upward, size: 18), onPressed: () => act(() => mv(o, 1))),
            IconButton(icon: const Icon(Icons.arrow_downward, size: 18), onPressed: () => act(() => mv(o, -1))),
            IconButton(
                icon: const Icon(Icons.delete_outline, size: 18),
                onPressed: () => act(() {
                      objs.remove(o);
                      if (sel == o) sel = null;
                      if (cur == o) cur = null;
                    })),
          ]),
        ),
    ]);
  }

  Widget propsTab() {
    final s = sel;
    if (s == null) {
      return const Center(child: Text('Nothing selected', style: TextStyle(color: Colors.white54)));
    }
    final r = s.path().getBounds();
    Widget f(String l, double v) => Expanded(
          child: Container(
            margin: const EdgeInsets.all(3),
            padding: const EdgeInsets.all(7),
            decoration: BoxDecoration(color: const Color(0xFF1E1E1E), borderRadius: BorderRadius.circular(3)),
            child: Text(l + '   ' + v.toStringAsFixed(1) + ' px', style: const TextStyle(fontSize: 12)),
          ),
        );
    return Padding(
      padding: const EdgeInsets.all(8),
      child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
        Text(s.name, style: const TextStyle(fontWeight: FontWeight.bold)),
        const SizedBox(height: 4),
        Row(children: [f('X', r.left), f('Y', r.top)]),
        Row(children: [f('W', r.width), f('H', r.height)]),
        Row(children: [
          TextButton.icon(onPressed: dup, icon: const Icon(Icons.copy, size: 16), label: const Text('Duplicate')),
          TextButton.icon(onPressed: del, icon: const Icon(Icons.delete_outline, size: 16), label: const Text('Delete')),
        ]),
      ]),
    );
  }

  Widget panel() {
    switch (dock) {
      case 0:
        return colorTab();
      case 1:
        return strokeTab();
      case 2:
        return layersTab();
      default:
        return propsTab();
    }
  }

  Widget dockView() => Container(
        color: const Color(0xFF2B2B2B),
        child: SafeArea(
          top: false,
          child: Column(mainAxisSize: MainAxisSize.min, children: [
            Row(children: [
              for (var i = 0; i < dockNames.length; i++)
                Expanded(
                  child: InkWell(
                    onTap: () => setState(() {
                      if (dock == i) {
                        dockOpen = !dockOpen;
                      } else {
                        dock = i;
                        dockOpen = true;
                      }
                    }),
                    child: Container(
                      height: 32,
                      alignment: Alignment.center,
                      decoration: BoxDecoration(
                          border: Border(bottom: BorderSide(width: 2, color: dock == i && dockOpen ? accent : Colors.transparent))),
                      child: Text(dockNames[i], style: TextStyle(fontSize: 12, color: dock == i ? Colors.white : Colors.white54)),
                    ),
                  ),
                ),
            ]),
            if (dockOpen) SizedBox(height: 172, child: panel()),
          ]),
        ),
      );

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xFF323232),
      appBar: AppBar(
        toolbarHeight: 44,
        backgroundColor: const Color(0xFF232323),
        title: const Text('VectorLab', style: TextStyle(fontSize: 15)),
        actions: [
          IconButton(icon: const Icon(Icons.undo), onPressed: undo.isEmpty ? null : doUndo),
          IconButton(icon: const Icon(Icons.redo), onPressed: redo.isEmpty ? null : doRedo),
          IconButton(icon: const Icon(Icons.ios_share), onPressed: copySvg),
          PopupMenuButton<String>(
            icon: const Icon(Icons.menu),
            onSelected: (v) {
              switch (v) {
                case 'new':
                  push();
                  setState(() {
                    objs = [];
                    sel = cur = null;
                  });
                  break;
                case 'svg':
                  copySvg();
                  break;
                case 'fit':
                  fit();
                  break;
                case 'dup':
                  dup();
                  break;
                case 'del':
                  del();
                  break;
              }
            },
            itemBuilder: (_) => const [
              PopupMenuItem(value: 'new', child: Text('New')),
              PopupMenuItem(value: 'svg', child: Text('Export SVG (copy)')),
              PopupMenuItem(value: 'fit', child: Text('Fit Artboard in Window')),
              PopupMenuItem(value: 'dup', child: Text('Duplicate')),
              PopupMenuItem(value: 'del', child: Text('Delete')),
            ],
          ),
        ],
      ),
      body: Column(children: [
        Container(
          height: 28,
          color: const Color(0xFF232323),
          padding: const EdgeInsets.only(left: 6, right: 10),
          child: Row(children: [
            Container(
              padding: const EdgeInsets.symmetric(horizontal: 12),
              alignment: Alignment.center,
              color: const Color(0xFF3C3C3C),
              child: Text('Untitled-1 @ ${(zoom * 100).round()}% (RGB)', style: const TextStyle(fontSize: 11)),
            ),
            const Spacer(),
            Text(toolName[tool]!, style: const TextStyle(fontSize: 11, color: Colors.white54)),
          ]),
        ),
        Expanded(
          child: Row(children: [
            toolbar(),
            Expanded(
              child: Column(children: [
                SizedBox(
                  height: 18,
                  child: Row(children: [
                    Container(width: 22, color: const Color(0xFF2B2B2B)),
                    Expanded(child: CustomPaint(painter: Ruler(true, zoom, off.dx), size: Size.infinite)),
                  ]),
                ),
                Expanded(
                  child: Row(children: [
                    SizedBox(width: 22, child: CustomPaint(painter: Ruler(false, zoom, off.dy), size: Size.infinite)),
                    Expanded(
                      child: ClipRect(
                        child: Listener(
                          behavior: HitTestBehavior.opaque,
                          onPointerDown: down,
                          onPointerMove: move,
                          onPointerUp: up,
                          onPointerCancel: up,
                          child: Container(
                            color: const Color(0xFF535353),
                            child: CustomPaint(painter: Painter(objs, tmp, sel, zoom, off), size: Size.infinite),
                          ),
                        ),
                      ),
                    ),
                  ]),
                ),
              ]),
            ),
          ]),
        ),
        dockView(),
      ]),
    );
  }
}
