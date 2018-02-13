## Tips

### VueGoogleMaps

If you are using [VueGoogleMaps](https://github.com/xkjyeah/vue-google-maps) inside a [Tabs](https://wffranco.github.io/vue-strap/#tabs) component, the map [may not display correctly after it is hidden](https://stackoverflow.com/questions/4700594/google-maps-displaynone-problem). To correct this, try setting an event listener to resize the map:

    <tabs nav-style="tabs" @active="tabActive">

    methods: {
        tabActive(index) {
            this.$gmapDefaultResizeBus.$emit('resize');
        }
    },
