### Teensy için programlama ipuçları


+ Programlama da kullanabileceğiniz klavye tuşları

![keys](https://github.com/besimaltnok/teensy/blob/master/keys.png)

+ **Windows + R**

```python

# Kullanımı : WindowsR(); 
void WindowsR(){

    Keyboard.set_modifier(MODIFIERKEY_RIGHT_GUI);

    Keyboard.set_key1(KEY_R);

    Keyboard.send_now();

    delay(500);

    Keyboard.set_modifier(0);

    Keyboard.set_key1(0);

    Keyboard.send_now();
    
    delay(5000);

}

```

+ **Herhangi bir tuşa basıp bırakmak**

```python

# Kullanımı : BasveBirak(KEY_TAB, 6);

void BasveBirak(int KeyCode,int KeyCount){
	int KeyCounter=0;
	for (KeyCounter=0; KeyCounter!=KeyCount; KeyCounter++){
		Keyboard.set_key1(KeyCode);
		Keyboard.send_now();
		Keyboard.set_key1(0); 
		Keyboard.send_now();
	}
}

```

+ **Aktif bir uygulama penceresini kapatmak**

```python

# Türkçe sistemler için

void AktifPencereKapat(){

    Keyboard.set_modifier(MODIFIERKEY_ALT);

    Keyboard.set_key1(KEY_SPACE);

    Keyboard.send_now();

    delay(500);

    Keyboard.set_modifier(0);

    Keyboard.set_key1(0);

    Keyboard.send_now();
    
    delay(5000);
    
    Keyboard.set_key1(KEY_K);

    Keyboard.send_now();

}

```