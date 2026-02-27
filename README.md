# honenoyotsukosupai-hash.github.io
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'dart:convert';
import 'dart:math';

void main() {
  runApp(GrowthPiggyWebApp());
}

class GrowthPiggyWebApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: '成長貯金箱',
      theme: ThemeData(primarySwatch: Colors.pink),
      home: GrowthPiggyHomePage(),
    );
  }
}

class GrowthPiggyHomePage extends StatefulWidget {
  @override
  _GrowthPiggyHomePageState createState() => _GrowthPiggyHomePageState();
}

class _GrowthPiggyHomePageState extends State<GrowthPiggyHomePage>
    with SingleTickerProviderStateMixin {
  TextEditingController _controller = TextEditingController();
  List<String> _entries = [];
  bool _broken = false;

  late AnimationController _animController;
  List<Offset> _fragments = [];

  @override
  void initState() {
    super.initState();
    _loadEntries();

    _animController = AnimationController(
        vsync: this, duration: Duration(milliseconds: 800))
      ..addListener(() {
        setState(() {});
      })
      ..addStatusListener((status) {
        if (status == AnimationStatus.completed) {
          setState(() {
            _broken = true;
          });
        }
      });
  }

  Future<void> _loadEntries() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    String? data = prefs.getString('growthEntries');
    if (data != null) {
      List<dynamic> list = jsonDecode(data);
      setState(() {
        _entries = list.cast<String>();
      });
    }
  }

  Future<void> _saveEntries() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    await prefs.setString('growthEntries', jsonEncode(_entries));
  }

  void _addEntry() {
    String text = _controller.text.trim();
    if (text.isEmpty) return;
    if (_entries.length >= 100) {
      ScaffoldMessenger.of(context)
          .showSnackBar(SnackBar(content: Text('貯金箱は最大100件までです！')));
      return;
    }
    setState(() {
      _entries.add(text);
      _controller.clear();
    });
    _saveEntries();
  }

  void _breakPiggy() {
    if (_entries.isEmpty) {
      ScaffoldMessenger.of(context)
          .showSnackBar(SnackBar(content: Text('まだ何も貯金されていません！')));
      return;
    }
    _fragments = List.generate(
        20,
        (_) => Offset(
            Random().nextDouble() * 200 - 100, Random().nextDouble() * -150));
    _animController.forward(from: 0);
  }

  @override
  void dispose() {
    _controller.dispose();
    _animController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('成長貯金箱')),
      body: LayoutBuilder(builder: (context, constraints) {
        bool isMobile = constraints.maxWidth < 600;
        return Padding(
          padding: EdgeInsets.all(16),
          child: _broken
              ? _buildEntryList()
              : Stack(
                  alignment: Alignment.center,
                  children: [
                    _buildPiggyBox(isMobile),
                    ..._buildFragments(isMobile),
                  ],
                ),
        );
      }),
    );
  }

  Widget _buildPiggyBox(bool isMobile) {
    double scale = 1.0 - _animController.value;
    return Transform.scale(
      scale: scale,
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Image.network(
            'https://i.imgur.com/LPqM8lm.png', // 豚の貯金箱画像
            width: isMobile ? 150 : 250,
            height: isMobile ? 150 : 250,
          ),
          SizedBox(height: 20),
          TextField(
            controller: _controller,
            maxLines: 3,
            decoration: InputDecoration(
              border: OutlineInputBorder(),
              hintText: '今日の成長を書こう',
            ),
          ),
          SizedBox(height: 10),
          ElevatedButton(onPressed: _addEntry, child: Text('貯金')),
          SizedBox(height: 10),
          Text('豚の貯金箱をタップすると割れます'),
          SizedBox(height: 10),
          GestureDetector(
            onTap: _breakPiggy,
            child: Icon(Icons.breaking_news, size: 50, color: Colors.redAccent),
          ),
        ],
      ),
    );
  }

  List<Widget> _buildFragments(bool isMobile) {
    double progress = _animController.value;
    return _fragments
        .map((offset) => Transform.translate(
              offset: Offset(offset.dx * progress, offset.dy * progress),
              child: Container(
                width: 20,
                height: 20,
                color: Colors.pinkAccent,
              ),
            ))
        .toList();
  }

  Widget _buildEntryList() {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        Text(
          '成長リスト',
          style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
        ),
        Divider(),
        Expanded(
          child: ListView.builder(
            itemCount: _entries.length,
            itemBuilder: (context, index) {
              return Card(
                color: Colors.orange[100],
                margin: EdgeInsets.symmetric(vertical: 4),
                child: Padding(
                  padding: EdgeInsets.all(8),
                  child: Text('Day ${index + 1}: ${_entries[index]}'),
                ),
              );
            },
          ),
        ),
        ElevatedButton(
          onPressed: () {
            setState(() {
              _broken = false;
              _animController.reset();
            });
          },
          child: Text('戻る'),
        ),
      ],
    );
  }
}
