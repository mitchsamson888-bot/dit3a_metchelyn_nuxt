<template>
  <div>
    <v-app>
      <v-navigation-drawer

      >
        <v-list>
          <v-list-item
            prepend-avatar="https://randomuser.me/api/portraits/women/85.jpg"
            subtitle="DIT3A"
            title="Metchelyn R. Samson "
          ></v-list-item>
        </v-list>

        <v-divider></v-divider>

        <v-list density="compact" nav>
          <v-list-item to="/" prepend-icon="mdi-halloween" title="Dashboard" value="myfiles"></v-list-item>
          <v-list-item to="inventory" prepend-icon="mdi-emoticon-poop-outline" title="Inventory" value="shared"></v-list-item>
          <v-list-item prepend-icon=" mdi-cat" title="Category" value="Category"></v-list-item>
        </v-list>
      </v-navigation-drawer>

      <v-app-bar :elevation="2">
  <template v-slot:prepend>
    <v-app-bar-nav-icon></v-app-bar-nav-icon>
  </template>

  <v-app-bar-title>Application Bar</v-app-bar-title>
</v-app-bar>

    </v-app>
  </div>
</template>