Related documents from CKAN documentation:
* http://docs.ckan.org/en/latest/contributing/string-i18n.html
* http://docs.ckan.org/en/latest/contributing/i18n.html

The "extra" fields are located in the template at ckan/templates/package/snippets/additional_info.html:73..81
```
      {% block extras scoped %}
        {% for extra in h.sorted_extras(pkg_dict.extras) %}
          {% set key, value = extra %}
          <tr rel="dc:relation" resource="_:extra{{ i }}">
            <th scope="row" class="dataset-label" property="rdfs:label">{{ _(key) }}</th>
            <td class="dataset-details" property="rdf:value">{{ value }}</td>
          </tr>
        {% endfor %}
      {% endblock %}
```

The keys are mapped to the translation engine via syntax, i.e. {{ _(key) }}. Thus any value provided as a key, for instance "contact-email", will be matched against the particular translation file and substituted if found there.

For instance, in case user navigated CKAN under German language (i.e. http://127.0.0.1:5000/de by default for development version or http://yourckan.org/de for production deployment) and opened a dataset imported from CSW of Geomis Sachsen: http://yourckan.org/de/dataset/vorranggebiet-trassensicherung-eisenbahnstrecke-ohne-personenverkehr.

Translation engine will look into de locale under ckan/i18n/de/LC_MESSAGES/ckan.mo, which is compiled from ckan/i18n/de/LC_MESSAGES/ckan.po and substitute the string "contact-email" to what is specified there.

Please, be aware of the fact, that this repository does not have i18n folder in it, but extracted it in the separate repository for convenience. [The repository with translation files.](https://github.com/eccenca/ckan-internationalize) 

In general, to provide the German localization for "extra" field keys, the simplest procedure would be as follows:
- Check out the exact name of the field to be translated by navigating the package/resource page. For instance, user translates "contact-email", therefore he copies "contact-email" to the buffer.
- Edit ckan/i18n/de/LC_MESSAGES/ckan.po and append the necessary translation to the end of the file. In our case that would be.
```
# This is comment: additional translations for package extra fields
# The next line provides exact place in template where the translation occurs
# ckan/templates/package/snippets/additional_info.html:77
msgid "contact-email"
msgstr "Kontakt E-mail"
```
- Compile ckan.mo from ckan.po for German locale by running the following command (should be in ckan folder, where setup.py is located):
```
python setup.py compile_catalog --locale de
```
- Restart CKAN

To deal with localization of values in the "extra" fields we can mark ```{{ value }}``` as ```{{ _(value) }}``` in the same template at ckan/templates/package/snippets/additional_info.html:73..81
```
      {% block extras scoped %}
        {% for extra in h.sorted_extras(pkg_dict.extras) %}
          {% set key, value = extra %}
          <tr rel="dc:relation" resource="_:extra{{ i }}">
            <th scope="row" class="dataset-label" property="rdfs:label">{{ _(key) }}</th>
            <td class="dataset-details" property="rdf:value">{{ _(value) }}</td>
          </tr>
        {% endfor %}
      {% endblock %}
```
After this edit the translations for the values of the extra fields can be dealt in the same fashion as for keys (see the procedure above).

For instance, to substitute ```[{"type": "publication", "value": "2013-03-04"}]``` to ```Published at 2013-03-04``` you have to append ckan/i18n/de/LC_MESSAGES/ckan.po (then compile it and restart CKAN):
```
#Escape " characters inside the string!
msgid "[{\"type\": \"publication\", \"value\": \"2013-03-04\"}]"
msgstr "Veroeffentlicht 2013-03-04"
```