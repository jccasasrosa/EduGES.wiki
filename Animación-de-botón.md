Para hacer que un input de texto en React Native se suba hacia arriba cuando se pulsa, puedes usar la propiedad onFocus del input y una función que modifique la posición del elemento en la pantalla.

Aquí te dejo un ejemplo de cómo podrías hacerlo:

Copy code
import { View, TextInput, StyleSheet, Animated } from 'react-native';

function MyInput(props) {
  const [offset, setOffset] = useState(new Animated.ValueXY({ x: 0, y: 0 }));

  const handleFocus = () => {
    // Calcula la posición del input en la pantalla
    const inputPosition = ReactNative.findNodeHandle(inputRef.current).getBoundingClientRect();

    // Calcula la diferencia entre la posición del input y la parte superior de la pantalla
    const inputTop = inputPosition.y;
    const difference = inputTop - offset.y;

    // Si la diferencia es mayor a cero, significa que el input está oculto por la parte superior de la pantalla
    if (difference > 0) {
      // Mueve el input hacia arriba hasta que sea visible
      Animated.spring(offset, {
        toValue: { x: 0, y: -difference },
        bounciness: 0,
      }).start();
    }
  };

  const handleBlur = () => {
    // Vuelve a poner el input en su posición original
    Animated.spring(offset, {
      toValue: { x: 0, y: 0 },
      bounciness: 0,
    }).start();
  };

  const inputRef = useRef();

  return (
    <Animated.View style={[styles.container, { transform: [{ translateY: offset.y }] }]}>
      <TextInput
        ref={inputRef}
        onFocus={handleFocus}
        onBlur={handleBlur}
        {...props}
      />
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  container: {
    position: 'absolute',
    top: 0,
    left: 0,
    right: 0,
    bottom: 0,
  },
});
En este ejemplo, se usa la función Animated.spring para mover el input de forma suave hacia arriba cuando se pulsa y volverlo a su posición original cuando se pierde el foco. También se usa la función ReactNative.findNodeHandle para obtener la posición del input en la pantalla y calcular cuánto se debe mover el elemento para que sea visible.





**********************************************VERSION CON EL CODIGO PARA EJECUTAR

import { View, TextInput, StyleSheet, Animated } from 'react-native';

function MyInput(props) {
  const [offset, setOffset] = useState(new Animated.ValueXY({ x: 0, y: 0 }));

  const handleFocus = () => {
    // Calcula la posición del input en la pantalla
    const inputPosition = ReactNative.findNodeHandle(inputRef.current).getBoundingClientRect();

    // Calcula la diferencia entre la posición del input y la parte superior de la pantalla
    const inputTop = inputPosition.y;
    const difference = inputTop - offset.y;

    // Si la diferencia es mayor a cero, significa que el input está oculto por la parte superior de la pantalla
    if (difference > 0) {
      // Mueve el input hacia arriba hasta que sea visible
      Animated.spring(offset, {
        toValue: { x: 0, y: -difference },
        bounciness: 0,
      }).start();
    }
  };

  const handleBlur = () => {
    // Vuelve a poner el input en su posición original
    Animated.spring(offset, {
      toValue: { x: 0, y: 0 },
      bounciness: 0,
    }).start();
  };

  const inputRef = useRef();

  return (
    <Animated.View style={[styles.container, { transform: [{ translateY: offset.y }] }]}>
      <TextInput
        ref={inputRef}
        onFocus={handleFocus}
        onBlur={handleBlur}
        {...props}
      />
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  container: {
    position: 'absolute',
    top: 0,
    left: 0,
    right: 0,
    bottom: 0,
  },
});
Para usar este componente, simplemente tienes que importarlo y usarlo en tu código de la siguiente manera:

Copy code
import MyInput from './MyInput';

function MyForm() {
  return (
    <View>
      <MyInput />
    </View>
  );
}
