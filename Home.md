Welcome to the android-studio wiki!
<br>
<br>
## Create Connection sqlite 
<br>
        SQLiteDatabase sqLiteDatabase = getBaseContext().openOrCreateDatabase("fecigindev.db",MODE_PRIVATE, null);<br>
        sqLiteDatabase.execSQL("CREATE TABLE contact(nama TEXT, phone INTEGER, email TEXT)");<br>
        sqLiteDatabase.execSQL("INSERT INTO contact(nama, phone, email) VALUES ('jhon', 5151, 'jhon@gokill.com')");<br>
        sqLiteDatabase.execSQL("SELECT * FROM contact");<br>

Cursor query = sqLiteDatabase.rawQuery("SELECT * FROM contact", null);<br>
        while (query.moveToFirst()){<br>
            String nama = query.getString(0);<br>
            int phone = query.getInt(1);<br>
            String email = query.getString(2);<br>
            Toast.makeText(this," nama:"+nama+" phone: "+phone+" email: "+email+" ",Toast.LENGTH_LONG).show();<br>
        }
<br><br>

## Create Layout table
    <TableLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/tablelayout">

        <TableRow
            android:id="@+id/tableRow1"
            android:layout_width="fill_parent"
            android:layout_height="wrap_content"
            android:background="#000" />

        <TableRow
            android:id="@+id/tableRow2"
            android:layout_width="fill_parent"
            android:layout_height="wrap_content"
            android:background="#000" />

    </TableLayout>