Welcome to the android-studio wiki!
        SQLiteDatabase sqLiteDatabase = getBaseContext().openOrCreateDatabase("fecigindev.db",MODE_PRIVATE, null);
        sqLiteDatabase.execSQL("CREATE TABLE contact(nama TEXT, phone INTEGER, email TEXT)");
        sqLiteDatabase.execSQL("INSERT INTO contact(nama, phone, email) VALUES ('jhon', 5151, 'jhon@gokill.com')");
        sqLiteDatabase.execSQL("SELECT * FROM contact");