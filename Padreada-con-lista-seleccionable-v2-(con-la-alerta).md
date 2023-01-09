import React, { useState } from 'react';
import { Text, View, StyleSheet, Pressable, ScrollView, Button, PixelRatio, Alert} from 'react-native';
import ListaMateria from './lista_elementos-horario';
import DateTimePickerModal from 'react-native-modal-datetime-picker';

const fontScale = PixelRatio.getPixelSizeForLayoutSize(5.5);
const fontScaleElementos = PixelRatio.getPixelSizeForLayoutSize(6.1);

const tit_reservas = "Reservas Pista A";

// Crea una lista con las horas comprendidas entre las 9:00 y las 14:00
const lista_horas = [];
for (let i = 9; i <= 14; i++) {
  hora = `${i}:00`
  lista_horas.push([hora, "🗸", ""]);
}


const lista_horas_sel = [];
for (let i = 10; i <= 12; i++) {
  hora = `${i}:00`
  lista_horas_sel.push(hora);
}

// Esta es la lista de horas seleccionadas para cada día
const selectedHoursPerDay = new Map();

export default function Home() {
  // Establece la fecha seleccionada inicialmente en la fecha actual
  const [selectedDate, setSelectedDate] = useState(new Date());
  // Establece el modal como oculto inicialmente
  const [isDatePickerVisible, setIsDatePickerVisible] = useState(false);

  // Establece el estado inicial de los elementos seleccionados como un arreglo vacío
  const [selectedItems, setSelectedItems] = React.useState([]);

  const handlePress = (item) => {
    // Si el elemento ya está seleccionado, lo eliminamos del arreglo
    if (selectedItems.includes(item)) {
      setSelectedItems(selectedItems.filter((i) => i !== item));
    } else {
      // Si el elemento no está seleccionado, lo añadimos al arreglo
      setSelectedItems([...selectedItems, item]);
    }
  };

  // Esta función se llama cuando se presiona el botón "Confirmar"
  const handleConfirm = () => {
    // Almacenamos las horas seleccionadas para el día seleccionado en la variable global
    selectedHoursPerDay.set(selectedDate, selectedItems);
    // Limpiamos el estado de elementos seleccionados
    setSelectedItems([]);
    
  };

  //ALERTA 
  const muestraModal = () => {
      Alert.alert(
        'Atención',
        '¿Seguro que quieres cerrar sesión?',
        [
          {
            text: 'Cancelar',
            onPress: () => console.log('Cancela'),
          },
          {
            text: 'Confirmar',
            onPress: () => handleConfirm(),
            style: 'destructive',
          },
        ]
      );
    };

  // Recuperamos las horas seleccionadas para el día seleccionado
  const selectedHours = selectedHoursPerDay.get(selectedDate) || [];

  return (
    <ScrollView style={styles.vistaScroll} contentContainerStyle={styles.contentContainer}>
      <View style={styles.container}>
        <View style={styles.dateContainer}>
          {/* Botón para mostrar el modal con el Date Picker */}
          <Button
            title={selectedDate.toLocaleDateString()}
            onPress={() => setIsDatePickerVisible(true)}
          />
          {/* Modal con el Date Picker */}
          <DateTimePickerModal
            isVisible={isDatePickerVisible}
            mode="date"
            date={selectedDate}
            onConfirm={(date) => {
              setSelectedDate(date);
              setIsDatePickerVisible(false);
            }}
            onCancel={() => setIsDatePickerVisible(false)}
          />
        </View>
        {/* Muestra la lista de horas */}
        <ListaMateria
          lista={lista_horas}
          tit={tit_reservas}
          onPress={handlePress}
          selected={selectedItems}
          selectedHoursNotAvaiables={selectedHours}
        />
        <Pressable style={styles.boton} onPress={muestraModal()}>
          <Text style={styles.textBoton}>Confirmar</Text>
        </Pressable>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    paddingTop: 40,
    //paddingTop: Constants.statusBarHeight,
    backgroundColor: '#ecf0f1',
    padding: 8,
  },
   boton: {
    borderRadius: 20,
    borderWidth: 1,
    marginTop: '3%',
    padding: '5%',
    backgroundColor: '#072838'
  },
  textBoton: {
    textAlign: "center",
    color: 'white',
    fontWeight: 'bold',
    fontSize: fontScale,
  },
  vistaScroll: {
    flex: 1,
    width: '100%',
  },
  contentContainer: {
  paddingTop: 30
  },
});