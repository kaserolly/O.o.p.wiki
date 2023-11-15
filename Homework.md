#include <iostream>
#include <cstring>

class MyString {
private:
    char* str;
    int len;

public:
    // Constructor cu 2 parametri
    MyString(const char* s = "") : len(strlen(s)) {
        str = new char[len + 1];
        strcpy(str, s);
    }

    // Constructor de copiere
    MyString(const MyString& other) : len(other.len) {
        str = new char[len + 1];
        strcpy(str, other.str);
    }

    // Destructor
    ~MyString() {
        delete[] str;
    }

    // Metoda de set
    void setString(const char* s) {
        delete[] str;
        len = strlen(s);
        str = new char[len + 1];
        strcpy(str, s);
    }

    // Metoda de get
    const char* getString() const {
        return str;
    }

    // Supraincarcare operator =
    MyString& operator=(const MyString& other) {
        if (this != &other) {
            delete[] str;
            len = other.len;
            str = new char[len + 1];
            strcpy(str, other.str);
        }
        return *this;
    }
};

int main() {
    // Evidentiere apel constructor cu parametri
    MyString str1("Hello");

    // Evidentiere apel constructor de copiere
    MyString str2 = str1;

    // Evidentiere apel operator =
    MyString str3;
    str3 = str1;

    // Afisare
    std::cout << "str1: " << str1.getString() << std::endl;
    std::cout << "str2: " << str2.getString() << std::endl;
    std::cout << "str3: " << str3.getString() << std::endl;

    return 0;
}
