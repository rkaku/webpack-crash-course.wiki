[Text Fields](https://material-ui.com/ja/components/text-fields/)

# Body Input

```jsx
import React from 'react';
import { makeStyles } from '@material-ui/core/styles';
import TextField from '@material-ui/core/TextField';

const useStyles = makeStyles(theme => ({
  container: {
    display: 'flex',
    flexWrap: 'wrap',
  },
  textField: {
    marginLeft: theme.spacing(1),
    marginRight: theme.spacing(1),
    width: 200,
  },
  dense: {
    marginTop: 19,
  },
  menu: {
    width: 200,
  },
}));

export default function TextFields() {
  const classes = useStyles();
  const [values, setValues] = React.useState({
    name: 'Cat in the Hat',
    age: '',
    multiline: 'Controlled',
    currency: 'EUR',
  });

  const handleChange = name => event => {
    setValues({ ...values, [name]: event.target.value });
  };

  return (
    <form className={classes.container} noValidate autoComplete="off">
      <TextField
        required
        error
        multiline
        rows="4"
        id="standard-full-width"
        label="Body"
        style={{ margin: 25 }}
        helperText="20文字以内で入力して下さい"
        fullWidth
        margin="normal"
        onChange={handleChange('name')}
        value={values.name}
      />
    </form>
  );
}
```