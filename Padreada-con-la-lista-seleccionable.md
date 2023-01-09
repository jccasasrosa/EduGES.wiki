import { View, Text, StyleSheet, PixelRatio, Pressable} from 'react-native';
import React, { useState } from 'react';

const fontScale = PixelRatio.getPixelSizeForLayoutSize(5.5);
const fontScaleElementos = PixelRatio.getPixelSizeForLayoutSize(6.1);


const TextoHoraClase = ({ Materia, Hora, Clase, onPress, selectednow, selectedHoursNotAvaiables }) => {
  // Determine si el elemento actual debe mostrarse en gris
  const disabled = selectedHoursNotAvaiables.includes(Materia);

  if(disabled){
    Hora = 'x'
  }

  return (
    <Pressable style={[ styles.card,
                        selectednow && styles.selectednow,
                        disabled && styles.disabled,
                      ]}
      key={Clase + Materia + Hora}
      onPress={onPress}
      disabled={disabled}
    >
      <Text style={styles.textClase}>{Clase}</Text>
      <Text style={styles.textMat}>{Materia}</Text>
      <Text style={styles.textDer}>{Hora}</Text>
    </Pressable>
  );
};


export default function ListaMateria({ lista, tit, selectedHoursNotAvaiables }) {
  // Crea un estado para cada elemento de la lista y establece su valor inicial en false
  const [selectedElements, setSelectedElements] = useState(lista.map(() => false));

  // Función que maneja el evento de presionar un elemento
  const handlePress = (index) => {
    // Verifica si el elemento está habilitado
    if (selectedHoursNotAvaiables.includes(lista[index][1])) {
      return;
    }
    // Crea una copia del estado de los elementos seleccionados
    const newSelectedElements = [...selectedElements];
    // Cambia el valor del elemento seleccionado en la copia del estado
    newSelectedElements[index] = !newSelectedElements[index];
    // Actualiza el estado con la copia modificada
    setSelectedElements(newSelectedElements);
  };

  return (
    <View style={styles.view}>
      <Text style={styles.subtitulo}>{tit}</Text>
      <View>
        <View>
          {lista.map((item, index) => (
            // Pasamos el índice y la función de manejo de presión al componente TextoHoraClase
            <TextoHoraClase
              Materia={item[0]}
              Hora={item[1]}
              Clase={item[2]}
              onPress={() => handlePress(index)}
              selectednow={selectedElements[index]}
              selectedHoursNotAvaiables={selectedHoursNotAvaiables}
            />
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
  selectednow: {
    backgroundColor: '#00ff00', // Verde claro
  },
  disabled: {
    backgroundColor: '#D3D3D3', // Gris claro
  },
  textClase: {
    borderRadius: 10,
    borderWidth: 1,
    paddingTop: 12, 
    paddingBottom: 12, 
    paddingLeft: 10, 
    paddingRight: 10,
    marginRight: 0,
    backgroundColor: '#f4f4f4',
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
    backgroundColor: '#f4f4f4',
    color: '#47525E',
    fontSize: fontScale,
    paddingLeft: 10, 
  },
  view: {
    backgroundColor: '#f4f4f4',
    paddingBottom: 20,
  }
});