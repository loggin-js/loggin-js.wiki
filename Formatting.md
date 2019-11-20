# Formatting


## Registering a formatter:
```js
logging.Formatter.register(
  'CUSTOM',
  '{time} - {user} | {channel} - {level} - {message} {data}', {
  props: {
    time: {
      transformers: ['date', 'lbl_cyan']
    },
    user: {
      transformers: ['cl_gray']
    },
    level: {
      transformers: ['string']
    },
    data: {
      transformers: ['json', 'cl_gray']
    },
    channel: {},
    message: {},
  }
}
);

```