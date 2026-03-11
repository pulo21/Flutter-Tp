import 'dart:io';
import 'dart:convert';

void main() {
  // Stored username
  const String storedUsername = "admin";

  // Stored password (hashed version of "1234")
  const String storedPasswordHash =
      "03ac674216f3e15c761ee1a5e255f067953623c8b388b4459e13f978d7c846f4";

  int attempts = 3;

  while (attempts > 0) {
    print("Enter username:");
    String? username = stdin.readLineSync();

    print("Enter password:");
    String? password = stdin.readLineSync();

    // Basic input validation
    if (username == null || password == null || username.isEmpty || password.isEmpty) {
      print("❌ Username or password cannot be empty.\n");
      attempts--;
      continue;
    }

    // Hash the entered password
    String passwordHash = sha256.convert(utf8.encode(password)).toString();

    // Check credentials
    if (username == storedUsername && passwordHash == storedPasswordHash) {
      print("✅ Login successful!");
      break;
    } else {
      attempts--;
      print("❌ Invalid credentials. Attempts left: $attempts\n");
    }

    if (attempts == 0) {
      print("🚫 Account locked. Too many failed attempts.");
    }
  }
}