Welcome to the android-studio wiki!
<br>
        SQLiteDatabase sqLiteDatabase = getBaseContext().openOrCreateDatabase("fecigindev.db",MODE_PRIVATE, null);<br>
        sqLiteDatabase.execSQL("CREATE TABLE contact(nama TEXT, phone INTEGER, email TEXT)");<br>
        sqLiteDatabase.execSQL("INSERT INTO contact(nama, phone, email) VALUES ('jhon', 5151, 'jhon@gokill.com')");<br>
        sqLiteDatabase.execSQL("SELECT * FROM contact");<br>