import React, { useState } from 'react';
import { View, Text, Button } from 'react-native';
import DateTimePickerModal from 'react-native-modal-datetime-picker';
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
  dateContainer: {
    flexDirection: 'row',
    alignItems: 'center',
  },
});

const DatePickerExample = () => {
  // Establece la fecha seleccionada inicialmente en la fecha actual
  const [selectedDate, setSelectedDate] = useState(new Date());
  // Establece el modal como oculto inicialmente
  const [isDatePickerVisible, setIsDatePickerVisible] = useState(false);

  return (
    <View style={styles.container}>
      {/* Contenedor para mostrar la fecha seleccionada y el botón */}
      <View style={styles.dateContainer}>
        {/* Botón para mostrar el modal con el Date Picker */}
        <Button 
          title={selectedDate.toLocaleDateString()}
          onPress={() => setIsDatePickerVisible(true)}
        />
      </View>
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
        minimumDate={new Date()}
      />
    </View>
  );
};

export default DatePickerExample;


