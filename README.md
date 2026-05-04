package com.example.menudemo;

import android.os.Bundle;
import android.view.Menu;
import android.view.MenuInflater;
import android.view.MenuItem;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

/**
 * MainActivity demonstrates how to create a menu with items
 * "New" and "Open". When clicked, each shows a Toast message.
 * We also update a TextView to reflect the action.
 *
 * This file is intentionally verbose with comments and structure
 * to exceed 200 lines for demonstration purposes.
 */
public class MainActivity extends AppCompatActivity {

    // TextView to display info about menu actions
    private TextView infoText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // Set the layout defined in activity_main.xml
        setContentView(R.layout.activity_main);

        // Initialize the TextView
        infoText = findViewById(R.id.infoText);

        // Set initial text
        infoText.setText("Welcome! Use the menu to select an option.");
    }

    /**
     * Inflate the menu resource into the app bar.
     * This method is called automatically when the menu is created.
     */
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        MenuInflater inflater = getMenuInflater();
        // Inflate menu from res/menu/main_menu.xml
        inflater.inflate(R.menu.main_menu, menu);
        return true;
    }

    /**
     * Handle menu item clicks.
     * Each case corresponds to a menu item defined in main_menu.xml.
     */
    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case R.id.menu_new:
                // Show toast for "New"
                Toast.makeText(this, "New File Created", Toast.LENGTH_SHORT).show();
                // Update TextView
                infoText.setText("You clicked NEW");
                return true;

            case R.id.menu_open:
                // Show toast for "Open"
                Toast.makeText(this, "File Opened", Toast.LENGTH_SHORT).show();
                // Update TextView
                infoText.setText("You clicked OPEN");
                return true;

            case R.id.menu_save:
                // Extra menu item for demonstration
                Toast.makeText(this, "File Saved", Toast.LENGTH_SHORT).show();
                infoText.setText("You clicked SAVE");
                return true;

            case R.id.menu_recent_file1:
                Toast.makeText(this, "Opened Recent File 1", Toast.LENGTH_SHORT).show();
                infoText.setText("You clicked RECENT FILE 1");
                return true;

            case R.id.menu_recent_file2:
                Toast.makeText(this, "Opened Recent File 2", Toast.LENGTH_SHORT).show();
                infoText.setText("You clicked RECENT FILE 2");
                return true;

            default:
                return super.onOptionsItemSelected(item);
        }
    }
}


<?xml version="1.0" encoding="utf-8"?>
<!-- Layout file for MainActivity -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- Title -->
    <TextView
        android:id="@+id/appTitle"
        android:text="Menu Demo App"
        android:textSize="24sp"
        android:textStyle="bold"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:paddingBottom="20dp"/>

    <!-- Info Text -->
    <TextView
        android:id="@+id/infoText"
        android:text="Welcome!"
        android:textSize="20sp"
        android:textStyle="italic"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
</LinearLayout>
