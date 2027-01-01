
import 'package:flutter/material.dart';
 
void main() => runApp(const ProfileApp());
 
class ProfileApp extends StatelessWidget {
  const ProfileApp({super.key});
 
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(colorSchemeSeed: const Color(0xFF1F6F78)),
      home: const ProfileScreen(),
    );
  }
}
 
class ProfileScreen extends StatelessWidget {
  const ProfileScreen({super.key});
 
  @override
  Widget build(BuildContext context) {
    final colors = Theme.of(context).colorScheme;
 
    return Scaffold(
      backgroundColor: colors.primaryContainer,
      body: SafeArea(
        child: Center(
          // Scrolls instead of overflowing on short screens
          child: SingleChildScrollView(
            padding: const EdgeInsets.all(16),
            child: Container(
              width: double.infinity,
              // Fills narrow screens, stops stretching on wide ones
              constraints: const BoxConstraints(maxWidth: 380),
              padding: const EdgeInsets.all(24),
              decoration: BoxDecoration(
                color: colors.surface,
                borderRadius: BorderRadius.circular(24),
              ),
              child: Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  CircleAvatar(
                    radius: 48,
                    backgroundColor: colors.primary,
                    child: Text(
                      'AS',
                      style: TextStyle(fontSize: 32, color: colors.onPrimary),
                    ),
                  ),
                  const SizedBox(height: 16),
                  const Text(
                    'Aarav Sharma',
                    textAlign: TextAlign.center,
                    style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
                  ),
                  const Text('Flutter Developer Intern',
                      textAlign: TextAlign.center),
                  const SizedBox(height: 24),
                  const ContactRow(icon: Icons.email, text: 'aarav@example.com'),
                  const ContactRow(icon: Icons.phone, text: '+91 00000 00000'),
                  const ContactRow(icon: Icons.location_on, text: 'Mumbai, India'),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }
}
 
class ContactRow extends StatelessWidget {
  const ContactRow({super.key, required this.icon, required this.text});
 
  final IconData icon;
  final String text;
 
  @override
  Widget build(BuildContext context) {
    final colors = Theme.of(context).colorScheme;
 
    return Container(
      margin: const EdgeInsets.only(bottom: 12),
      padding: const EdgeInsets.all(14),
      decoration: BoxDecoration(
        color: colors.surfaceContainerHighest,
        borderRadius: BorderRadius.circular(12),
      ),
      child: Row(
        children: [
          Icon(icon, color: colors.primary),
          const SizedBox(width: 12),
          // Expanded lets long text wrap instead of overflowing
          Expanded(child: Text(text)),
        ],
      ),
    );
  }
}
