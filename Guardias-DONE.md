import * as React from 'react';
import { Text, View, StyleSheet, Pressable, ScrollView } from 'react-native';
import ListaMateria from './Lista';

const tit_guardias = "Guardias previstas";
const lista_guardias = [["Hoy", "08:30", "2ºA"],["Hoy", "13:30", "3ºB"],["Mañana", "12:30", "1ºA"]];

export default function Home() {
  return (
    <ScrollView style={styles.vistaScroll}>
        <View style={styles.container}>
            <ListaMateria lista = {lista_guardias} tit = {tit_guardias}/>
            <Pressable style={styles.boton}  onPress={() => {}}>
                <Text style={styles.textBoton}>Notificar ausencia</Text>
            </Pressable>
        </View>
    </ScrollView>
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
    boton: {
        borderRadius: 40,
        borderWidth: 1,
        borderColor: '#FC5555',
        padding: 18,
        marginTop: 15,
        marginBottom: 120,
        backgroundColor: '#FC5555',
        alignSelf: 'center',
        width: '80%',
    },
    textBoton: {
        textAlign: "center",
        color: 'white',
        fontWeight: 'bold',
        fontSize: 20,
    },
    vistaScroll: {
        flex: 1,
        width: '100%',
    },
});

--------------------------------------------------------------------

import React from 'react';
import { View, Text, StyleSheet, PixelRatio } from 'react-native';

const fontScale = PixelRatio.getPixelSizeForLayoutSize(5.5);
const fontScaleElementos = PixelRatio.getPixelSizeForLayoutSize(6.1);

const TextoHoraClase = ({ Materia, Hora, Clase }) => (
    <View style={styles.card} key={Clase + Materia + Hora}>
      <Text style={styles.textClase}>{Clase}</Text>
      <Text style={styles.textMat}>{Materia}</Text>
      <Text style={styles.textDer}>{Hora}</Text>
    </View>
  );

export default function ListaMateria({ lista, tit }) {
  return ( 
    <View style={styles.view}>
      <Text style={styles.subtitulo}>{tit}</Text>
      <View>
        <View>
          {lista.map((item) => (
            <TextoHoraClase Materia={item[0]} Hora={item[1]} Clase={item[2]} />
          ))}
        </View>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({ 
  card: {
    top: 15, 
    margin: 12, 
    marginTop: 0, 
    paddingTop: 8, 
    paddingBottom: 8, 
    paddingLeft: 8, 
    paddingRight: 8, 
    fontSize: 15, 
    borderWidth: 2, 
    borderRadius: 15, 
    textAlign: 'left',
    backgroundColor: '#ffffff',
    flexDirection: 'row',
    bottom: 15,
  },
  textClase: {
    borderRadius: 10,
    borderWidth: 1,
    paddingTop: 12, 
    paddingBottom: 12, 
    paddingLeft: 10, 
    paddingRight: 10,
    marginRight: 0,
    backgroundColor: '#ecf0f1',
    fontSize: fontScaleElementos,
    alignContent: 'center',
    minWidth: 45,
  }, 
  textMat: {
    textAlign: 'left',
    color: '#47525E',
    fontSize: fontScaleElementos,
    paddingTop: 12, 
    paddingBottom: 12, 
    paddingLeft: 10, 
    paddingRight: 10,
    marginRight: 0,
    justifyContent: 'center',
    alignItems: 'center', 
    flex:1
  },  
  textDer: {
    textAlign: 'right',
    color: '#47525E',
    fontSize: fontScaleElementos,
    paddingTop: 12, 
    paddingBottom: 12, 
    paddingLeft: 10, 
    paddingRight: 10,
    marginRight: 0,
  }, 
  subtitulo: {
    backgroundColor: '#ecf0f1',
    color: '#47525E',
    fontSize: fontScale,
    paddingLeft: 10, 
  },
  view: {
    backgroundColor: '#ecf0f1',
    paddingBottom: 20,
  }
});