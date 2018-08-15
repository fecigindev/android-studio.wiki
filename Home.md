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
## add Colum to table
     int rowCount = firstNames.length;
        Log.d("Fill Table", "rowCount = " + rowCount);
        TableRow table = this.findViewById(R.id.tableRow1);
        TableRow table2 = this.findViewById(R.id.tableRow2);
        for (int i = 0; i < rowCount; i++) {
            // create new colum with textview
            TextView buattext = new TextView(this);
            //set backgroundcolor white
            buattext.setBackgroundColor(Color.BLACK);
            //set textcolor blue
            buattext.setTextColor(Color.BLUE);
            buattext.setText(String.valueOf(i + 1));
            table.addView(buattext);
            LinearLayout.LayoutParams llp = (LinearLayout.LayoutParams) buattext.getLayoutParams();
            llp.setMargins(0, 0, 0, 1);
            buattext.setLayoutParams(llp);
            buattext.setPadding(10, 10, 40, 3);

            // first name
            TextView firstN = new TextView(this);
            firstN.setBackgroundColor(Color.WHITE);
            firstN.setTextColor(Color.BLUE);
            firstN.setText(firstNames[i]);
            table2.addView(firstN);
            llp = (LinearLayout.LayoutParams) firstN.getLayoutParams();
            llp.setMargins(0, 0, 0, 1);
            firstN.setLayoutParams(llp);
            firstN.setPadding(10, 10, 20, 3);
        }
    }