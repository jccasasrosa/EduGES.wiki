import React from 'react';
import { View, Image, Text, StyleSheet, Button } from 'react-native';

const SettingsScreen = () => {
  return (
    <View style={styles.container}>
      <View style={styles.topContainer}>
        <Image style={styles.profileImage} source={require('./profile.png')} />
        <Text style={styles.profileName}>Profesor X</Text>
      </View>
      <View style={styles.optionContainer}>
        <Text style={styles.optionTitle}>Notificaciones</Text>
      </View>
      <View style={styles.optionContainer}>
        <Text style={styles.optionTitle}>Seguridad</Text>
      </View>
      <View style={styles.optionContainer}>
        <Text style={styles.optionTitle}>Idioma</Text>
      </View>
      <Button title="Cerrar sesión" color="#ff0000" />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center'
  },
  topContainer: {
    flexDirection: 'row',
    alignItems: 'center',
    marginTop: 50,
    marginBottom: 50
  },
  profileImage: {
    width: 100,
    height: 100,
    marginRight: 20
  },
  profileName: {
    fontSize: 24,
    fontWeight: 'bold'
  },
  optionContainer: {
    width: 300,
    marginBottom: 20,
    borderBottomColor: '#333',
    borderBottomWidth: 1
  },
  optionTitle: {
    fontSize: 20
  }
});


export default SettingsScreen;
