import React, { useState } from 'react';
import { View, Image, Text, StyleSheet, TextInput, Button, KeyboardAvoidingView, TouchableWithoutFeedback, Keyboard, Pressable, Platform } from 'react-native';

const LoginScreen = () => {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');

  return (
    <TouchableWithoutFeedback onPress={Keyboard.dismiss}>
      <KeyboardAvoidingView style={styles.container} keyboardVerticalOffset = {100} behavior={Platform.OS === "ios" ? "padding" : "height"} enabled>
        <Text style={styles.title}>EduGES</Text>
        <Image style={styles.image} source={require('./principal_logo.png')} />
        <View style={styles.contenedor}>
          <View style={styles.inputContainer}>
            <Image style={styles.icon} source={require('./persona.png')} />
            <TextInput
              style={styles.input}
              placeholder="Usuario"
              placeholderTextColor="#999"
              keyboardType="email-address"
              autoCapitalize="none"
              autoCorrect={false}
              returnKeyType="next"
              value={username}
              onChangeText={(text) => setUsername(text)}
              onSubmitEditing={() => passwordInput.focus()}
            />
          </View>
          <View style={styles.inputContainer}>
            <Image style={styles.icon} source={require('./e.png')} />
            <TextInput
              style={styles.input}
              placeholder="Contraseña"
              placeholderTextColor="#999"
              secureTextEntry={true}
              returnKeyType="go"
              value={password}
              onChangeText={(text) => setPassword(text)}
              ref={(input) => { passwordInput = input }}
            />
          </View>
          <Pressable style={styles.boton}  onPress={() => {}}>
            <Text style={styles.textBoton}>Entrar</Text>
          </Pressable>
        </View>
      </KeyboardAvoidingView>
    </TouchableWithoutFeedback>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 20,
  },
  contenedor: {
    justifyContent: 'center',
    //paddingHorizontal: 25,
  },
  boton: {
    borderRadius: 20,
    borderWidth: 1,
    padding: 15,
    backgroundColor: '#072838'
  },
  textBoton: {
    textAlign: "center",
    color: 'white',
    fontWeight: 'bold',
    fontSize: 20,
  },
  image: {
    width: 300,
    height: 300,
    marginBottom: 20
  },
  inputContainer: {
    flexDirection: 'row',
    alignItems: 'center'
  },
  icon: {
    width: 20,
    height: 20,
    marginRight: 10,
    marginBottom: 18,
  },
  input: {
    height: 40,
    width: 300,
    marginBottom: 20,
    paddingHorizontal: 10,
    borderRadius: 10,
    borderColor: '#333',
    borderWidth: 1
  }
});

export default LoginScreen;