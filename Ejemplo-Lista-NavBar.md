import * as React from 'react';
import { Text, View, StyleSheet } from 'react-native';
import Constants from 'expo-constants';
import ListaMateria from './components/Lista';
import AppBar from './components/NavBar';

export default function App() {
  return (
    <View style={styles.container}>
      <ListaMateria />
      <AppBar />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    paddingTop: 20,
    //paddingTop: Constants.statusBarHeight,
    backgroundColor: '#ecf0f1',
    padding: 8,
  },
});
