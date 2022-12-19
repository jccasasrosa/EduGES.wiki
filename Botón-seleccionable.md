import React from 'react';
import { Text, TouchableOpacity } from 'react-native';

class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      color: 'red'
    };
  }

  render() {
    return (
      <TouchableOpacity
        style={{ backgroundColor: this.state.color }}
        onPress={() => this.setState({ color: this.state.color === 'red' ? 'blue' : 'red' })}
      >
        <Text>Press me</Text>
      </TouchableOpacity>
    );
  }
}

export default MyComponent;