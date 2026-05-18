README.md copy
#include #include #include
using namespace std;
// Function to convert a single English letter to Morse code string charToMorse(char c) { // Convert character to uppercase to ensure uniformity c = toupper(c);
// Switch case mapping the English alphabet to Morse code using ASCII '.' and '-'
switch (c) {
    case 'A': return ".-";
    case 'B': return "-...";
    case 'C': return "-.-.";
    case 'D': return "-..";
    case 'E': return ".";
    case 'F': return "..-.";
    case 'G': return "--.";
    case 'H': return "....";
    case 'I': return "..";
    case 'J': return ".---";
    case 'K': return "-.-";
    case 'L': return ".-..";
    case 'M': return "--";
    case 'N': return "-.";
    case 'O': return "---";
    case 'Y': return "-.--";
    case 'P': return ".--.";
    case 'Q': return "--.-";
    case 'R': return ".-.";
    case 'S': return "...";
    case 'T': return "-";
    case 'U': return "..-";
    case 'V': return "...-";
    case 'W': return ".--";
    case 'X': return "-..-";
    case 'Z': return "--..";
    case ' ': return "   "; // 3 spaces to separate words clearly
    default:  return "";    // Ignore numbers or special punctuation for this task
}
}
int main() { string userInput; string fullMessageMorse = "";
cout << "=== English to Morse Code Translator ===" << endl;
cout << "Enter a short English message to translate: ";
getline(cin, userInput);

cout << "\n--- Individual Character Translations ---" << endl;

// Loop through each character of the input string
for (char c : userInput) {
    // Skip translating multiple consecutive spaces if any
    if (c == ' ' && (fullMessageMorse.empty() || fullMessageMorse.back() == ' ')) {
        continue;
    }

    string morseChar = charToMorse(c);

    if (!morseChar.empty()) {
        // Display individual letter translation requirement
        if (c != ' ') {
            cout << "'" << c << "' -> " << morseChar << endl;
            fullMessageMorse += morseChar + " "; // Single space between letters
        } else {
            cout << "[Space] -> Word Separator" << endl;
            fullMessageMorse += "/ "; // standard slash visual separator for words
        }
    }
}

// Display the final complete translated message formatted correctly
cout << "\n--- Final Formatted Morse Code Message ---" << endl;
cout << fullMessageMorse << endl;
cout << "==========================================" << endl;

return 0;
}

