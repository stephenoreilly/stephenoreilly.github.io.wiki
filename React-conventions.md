# Components

## Stateless Functional Component

```jsx
import React from 'react'
import PropTypes from 'prop-types'

function MyComponent({ }) {
  return (
    <div />
  )
}

MyComponent.propTypes = {
  // add Mycomponent propTypes
}

MyComponent.defaultProps = {
  // add Mycomponent default propTypes
}

export default MyComponent
```

## Class Component

```jsx
import React from 'react'
import PropTypes from 'prop-types'

class MyComponent extends React.Component {
  constructor(props) {
    super(props)
  }

  render() {
    return (
      <div />
    )
  }
}

MyComponent.propTypes = {
  // add Mycomponent propTypes
}

MyComponent.defaultProps = {
  // add Mycomponent default propTypes
}

export default MyComponent
```

## Redux containers

**Simple Container**

```jsx
import React from 'react'
import PropTypes from 'prop-types'
import MyComponent from '../MyComponent'
import { connect } from 'react-redux'

const mapStateToProps = state => ({
  // add container props
})

const mapDispatchToProps = dispatch => ({
  // add container dispatch props
})

export default connect(mapStateToProps, mapDispatchToProps)(MyComponent)
```

**Complex Container**
```jsx
import React from 'react'
import PropTypes from 'prop-types'
import MyComponent from '../MyComponent'
import { connect } from 'react-redux'

function MyComponentCainter(props) {
  return props.hasValue ? <MyComponent {...props} /> : false
}

MyComponentCainter.propTypes = {
  //add container propTypes
}

MyComponentCainter.defaultProps = {
  //add container default propTypes
}

const mapStateToProps = state => ({
  // add container props
})

const mapDispatchToProps = dispatch => ({
  // add container dispatch props
})

export default connect(mapStateToProps, mapDispatchToProps)(MyComponentCainter)

```

# Reducers

```js
/* Initial state */
const initialState = {
  value: 0,
  arrayValue: []
}

/* Reducers */
export default (state = initialState, { type, payload }) => {
  switch (type) {
    case 'SIMPLE_ACTION':
      return {
        ...state,
        value: state.value + 1
      }
    case 'COMPLEX_ACTION': {
      const { payloadParam } = payload
      return {
        ...state,
        arrayValue: state.arrayValue.concat([payloadParam])
      }
    }
    default:
      return state
  }
}

/* Selectors */

export const getValue = (state, argument1) => state.value

export const getFormattedValue = (state, argument1) => state.value * 5
```

# Tests

More examples here : [Test examples](./HOW-TO-TEST)

## Reducers

```jsx
import myReducer from '../reducer'

describe('myReducer', () => {
  describe('REDUCER_ACTION', () => {
    const action = { type: 'REDUCER_ACTION', payload: {} }

    it('updates existing state', () => {
      const state = myReducer({ loading: false }, action)
      const expectedState = { loading: true }
      expect(state).toEqual(expectedState)
    })

    it('with undefined state, it uses default state', () => {
      const state = myReducer(undefined, action)
      const expectedState = { loading: true }
      expect(state).toEqual(expectedState)
    })
  })
})

```

## Selectors

```js
import { mySelector } from '../reducer'

describe('selector', () => {
  describe('mySelector', () => {
    it('returns a value', () => {
      const state = {}
      expect(mySelector(state)).toEqual(aValue)
    })
  })
})
```

## Jest

```js
import React from 'react'
import { shallow } from 'enzyme-intl-helpers'
import MyComponent from '../../components/MyComponent'

const props = { }

describe('<MyComponent />', () => {
  const wrapper = shallow(<MyComponent {...props} />)

  it('has a FavoriteButton', () => {
    expect(wrapper.find(div).length).toBe(1)
  })
})
```


