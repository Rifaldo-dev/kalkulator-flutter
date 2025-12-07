# Jobsheet - Pembuatan Aplikasi Kalkulator Flutter

## Deskripsi
Membuat aplikasi kalkulator dengan Flutter yang dapat melakukan operasi matematika dasar dengan tampilan real-time dan responsif.

## Tujuan
- Memahami konsep StatefulWidget di Flutter
- Mengimplementasikan logika perhitungan matematika
- Membuat UI yang responsif dan user-friendly
- Mengelola state management sederhana

---

## Langkah 1: Persiapan Project

Buat project Flutter baru:
```bash
flutter create kalkulator
cd kalkulator
```

Buka file `pubspec.yaml` dan pastikan dependencies sudah benar:
```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
```

---

## Langkah 2: Buat Struktur Dasar Aplikasi

Buka file `lib/main.dart` dan hapus semua kode default. Mulai dengan import dan main function:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const KalkulatorApp());
}
```

---

## Langkah 3: Buat Widget KalkulatorApp

Tambahkan class `KalkulatorApp` sebagai root widget dengan dark theme:

```dart
class KalkulatorApp extends StatelessWidget {
  const KalkulatorApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Kalkulator',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        brightness: Brightness.dark,
        primarySwatch: Colors.blue,
        scaffoldBackgroundColor: Colors.black,
      ),
      home: const KalkulatorScreen(),
    );
  }
}
```

---

## Langkah 4: Buat StatefulWidget KalkulatorScreen

Buat class `KalkulatorScreen` yang akan menampung UI kalkulator:

```dart
class KalkulatorScreen extends StatefulWidget {
  const KalkulatorScreen({super.key});

  @override
  State<KalkulatorScreen> createState() => _KalkulatorScreenState();
}
```

---

## Langkah 5: Buat State Variables

Di dalam `_KalkulatorScreenState`, deklarasikan variabel untuk menyimpan ekspresi dan hasil:

```dart
class _KalkulatorScreenState extends State<KalkulatorScreen> {
  String _expression = '';
  String _result = '0';
  
  // Fungsi-fungsi akan ditambahkan di langkah berikutnya
}
```

---

## Langkah 6: Buat Fungsi _buttonPressed

Tambahkan fungsi untuk menangani input tombol:

```dart
void _buttonPressed(String buttonText) {
  setState(() {
    if (buttonText == 'C') {
      _expression = '';
      _result = '0';
    } else if (buttonText == '⌫') {
      if (_expression.isNotEmpty) {
        _expression = _expression.substring(0, _expression.length - 1);
        _calculateResult();
      }
    } else if (buttonText == '=') {
      if (_expression.isNotEmpty) {
        _expression = _result;
        _result = '0';
      }
    } else {
      _expression += buttonText;
      _calculateResult();
    }
  });
}
```

---

## Langkah 7: Buat Fungsi _calculateResult

Tambahkan fungsi untuk menghitung hasil secara real-time:

```dart
void _calculateResult() {
  try {
    String expr = _expression.replaceAll('×', '*').replaceAll('÷', '/');
    
    if (expr.isEmpty) {
      _result = '0';
      return;
    }
    
    if (expr.endsWith('+') || expr.endsWith('-') || 
        expr.endsWith('*') || expr.endsWith('/')) {
      return;
    }
    
    double result = _evaluateExpression(expr);
    
    if (result == result.toInt()) {
      _result = result.toInt().toString();
    } else {
      _result = result.toStringAsFixed(2).replaceAll(RegExp(r'\.?0+$'), '');
    }
  } catch (e) {
    _result = '0';
  }
}
```

---

## Langkah 8: Buat Fungsi _evaluateExpression

Tambahkan fungsi untuk parsing dan evaluasi ekspresi matematika:

```dart
double _evaluateExpression(String expr) {
  List<String> tokens = [];
  String currentNumber = '';
  
  // Parsing ekspresi menjadi tokens
  for (int i = 0; i < expr.length; i++) {
    String char = expr[i];
    if (char == '+' || char == '-' || char == '*' || char == '/') {
      if (currentNumber.isNotEmpty) {
        tokens.add(currentNumber);
        currentNumber = '';
      }
      tokens.add(char);
    } else {
      currentNumber += char;
    }
  }
  if (currentNumber.isNotEmpty) {
    tokens.add(currentNumber);
  }
  
  // Hitung perkalian dan pembagian terlebih dahulu
  for (int i = 1; i < tokens.length - 1; i++) {
    if (tokens[i] == '*' || tokens[i] == '/') {
      double left = double.parse(tokens[i - 1]);
      double right = double.parse(tokens[i + 1]);
      double result = tokens[i] == '*' ? left * right : left / right;
      tokens[i - 1] = result.toString();
      tokens.removeAt(i);
      tokens.removeAt(i);
      i--;
    }
  }
  
  // Hitung penjumlahan dan pengurangan
  double result = double.parse(tokens[0]);
  for (int i = 1; i < tokens.length - 1; i += 2) {
    String operator = tokens[i];
    double operand = double.parse(tokens[i + 1]);
    if (operator == '+') {
      result += operand;
    } else if (operator == '-') {
      result -= operand;
    }
  }
  
  return result;
}
```

---

## Langkah 9: Buat Fungsi _buildButton

Tambahkan fungsi untuk membuat widget tombol:

```dart
Widget _buildButton(String buttonText, {Color? color, Color? textColor}) {
  return Expanded(
    child: Padding(
      padding: const EdgeInsets.all(8.0),
      child: ElevatedButton(
        onPressed: () => _buttonPressed(buttonText),
        style: ElevatedButton.styleFrom(
          backgroundColor: color ?? Colors.grey[850],
          foregroundColor: textColor ?? Colors.white,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(20),
          ),
          padding: const EdgeInsets.all(24),
        ),
        child: Text(
          buttonText,
          style: const TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
        ),
      ),
    ),
  );
}
```

---

## Langkah 10: Buat UI Layout

Tambahkan method `build` untuk membuat tampilan kalkulator:

```dart
@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: const Text('Kalkulator'),
      centerTitle: true,
      backgroundColor: Colors.grey[900],
    ),
    body: Column(
      children: [
        // Display area
        Expanded(
          child: Container(
            padding: const EdgeInsets.all(24),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.end,
              crossAxisAlignment: CrossAxisAlignment.end,
              children: [
                Text(
                  _expression.isEmpty ? '0' : _expression,
                  style: TextStyle(
                    fontSize: 32,
                    color: Colors.grey[400],
                  ),
                  maxLines: 2,
                  overflow: TextOverflow.ellipsis,
                ),
                const SizedBox(height: 8),
                Text(
                  _result,
                  style: const TextStyle(
                    fontSize: 48,
                    fontWeight: FontWeight.bold,
                    color: Colors.white,
                  ),
                  maxLines: 1,
                  overflow: TextOverflow.ellipsis,
                ),
              ],
            ),
          ),
        ),
        // Buttons area - akan ditambahkan di langkah berikutnya
      ],
    ),
  );
}
```

---

## Langkah 11: Tambahkan Tombol-Tombol Kalkulator

Lengkapi bagian buttons di dalam `Column` pada method `build`:

```dart
Column(
  children: [
    Row(
      children: [
        _buildButton('C', color: Colors.red[700]),
        _buildButton('⌫', color: Colors.orange[700]),
        _buildButton('÷', color: Colors.blue[700]),
      ],
    ),
    Row(
      children: [
        _buildButton('7'),
        _buildButton('8'),
        _buildButton('9'),
        _buildButton('×', color: Colors.blue[700]),
      ],
    ),
    Row(
      children: [
        _buildButton('4'),
        _buildButton('5'),
        _buildButton('6'),
        _buildButton('-', color: Colors.blue[700]),
      ],
    ),
    Row(
      children: [
        _buildButton('1'),
        _buildButton('2'),
        _buildButton('3'),
        _buildButton('+', color: Colors.blue[700]),
      ],
    ),
    Row(
      children: [
        _buildButton('0'),
        _buildButton('.'),
        _buildButton('=', color: Colors.green[700]),
      ],
    ),
  ],
),
```

---

## Langkah 12: Testing Aplikasi

Jalankan aplikasi dengan perintah:
```bash
flutter run
```

Atau untuk web:
```bash
flutter run -d chrome
```

---

## Hasil Akhir

Aplikasi kalkulator dengan fitur:
- ✅ Operasi matematika dasar (+, -, ×, ÷)
- ✅ Display real-time (ekspresi + hasil)
- ✅ Tombol Clear dan Backspace
- ✅ Support desimal
- ✅ Perhitungan otomatis
- ✅ Urutan operasi yang benar
- ✅ Dark theme modern

```
┌─────────────────────┐
│    Kalkulator       │
├─────────────────────┤
│         1+1         │ ← Ekspresi
│          2          │ ← Hasil
├─────────────────────┤
│  [C]  [⌫]  [÷]     │
│  [7]  [8]  [9] [×] │
│  [4]  [5]  [6] [-] │
│  [1]  [2]  [3] [+] │
│  [0]  [.]  [=]     │
└─────────────────────┘
```

---

## Pengembangan Lebih Lanjut

- Tambahkan history perhitungan
- Support operasi lanjutan (%, √, ^)
- Mode scientific calculator
- Keyboard support
- Animasi transisi
- Theme switcher
