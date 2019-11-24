### Firebase Module

`npm install firebase @angular/fire --save`

create a new module

`ng g m firebase`

```
import { NgModule } from '@angular/core';
import { AngularFireAuthGuard } from '@angular/fire/auth-guard';
import { AngularFireModule } from '@angular/fire';
import { AngularFirestoreModule } from '@angular/fire/firestore';
import { AngularFireStorageModule } from '@angular/fire/storage';
import { AngularFireAuthModule } from '@angular/fire/auth';

import { environment } from 'src/environments/environment';

@NgModule({
    imports: [
        AngularFireModule.initializeApp(environment.firebaseConfig),
        AngularFirestoreModule,
        AngularFireAuthModule,
        AngularFireStorageModule
    ],
    exports: [
        AngularFireModule,
        AngularFirestoreModule,
        AngularFireAuthModule,
        AngularFireStorageModule
    ],
    providers: [AngularFireAuthGuard]
})
export class FirebaseModule {}

```

## Auth

`ng g s firebase/services/auth`

```
import { Injectable } from "@angular/core";
import { AngularFireAuth } from "@angular/fire/auth";
import { auth } from "firebase/app";
import { Observable } from "rxjs";

@Injectable({
    providedIn: "root"
})
export class AuthService {
    constructor(public afAuth: AngularFireAuth) {}

    getUser(): Observable<any> {
        return this.afAuth.user;
    }

    loginGoogle() {
        this.afAuth.auth.signInWithPopup(new auth.GoogleAuthProvider());
    }

    logout() {
        this.afAuth.auth.signOut();
    }
}

```

## Firestore

'ng g s firebase/services/firestore'

```
import { Injectable } from "@angular/core";
import { AngularFirestore } from "@angular/fire/firestore";

import { Observable } from "rxjs";
import { map } from "rxjs/operators";

@Injectable({
    providedIn: "root"
})
export class FirestoreService {
    constructor(private db: AngularFirestore) {}

    getCollection(collectionName: string): Observable<any[]> {
        return this.db.collection(collectionName).valueChanges();
    }

    getSnapshotCollection(collectionName: string): Observable<any[]> {
        return this.db
            .collection(collectionName)
            .snapshotChanges()
            .pipe(
                map(actions =>
                    actions.map(a => {
                        const data = a.payload.doc.data();
                        const id = a.payload.doc.id;
                        return { id, ...data };
                    })
                )
            );
    }

    getDocument(collectionName: string, documentId: string): Observable<any> {
        return this.db
            .doc<any>(`${collectionName}/${documentId}`)
            .valueChanges();
    }

    addDocument(collectionName: string, document: {}): void {
        this.db.collection<any>(`${collectionName}`).add(document);
    }

    updateDocument(
        collectionName: string,
        documentId: string,
        document: {}
    ): void {
        this.db.doc<any>(`${collectionName}/${documentId}`).update(document);
    }

    deleteDocument(collectionName: string, documentId: string): void {
        this.db.doc<any>(`${collectionName}/${documentId}`).delete();
    }
}

```

## Storage

`ng g s firebase/services/storage`

```
import { Injectable } from '@angular/core';
import { AngularFireStorage } from '@angular/fire/storage';
import { Observable, iif, of, from } from 'rxjs';
import { switchMap, mergeMap, map } from 'rxjs/operators';

@Injectable({
    providedIn: 'root'
})
export class StorageService {
    constructor(private storage: AngularFireStorage) {}

    put(filePath: string, file: File): Observable<any> {
        const fileRef = this.storage.ref(filePath);
        const task = fileRef.put(file);
        return task.snapshotChanges().pipe(
            mergeMap(d =>
                iif(
                    () => d.bytesTransferred < d.totalBytes,
                    of(d),
                    of(d).pipe(
                        switchMap(() => fileRef.getDownloadURL()),
                        map(url => ({ ...d, url }))
                    )
                )
            )
        );
    }

    delete(url: string): Observable<any> {
        return from(this.storage.storage.refFromURL(url).delete());
    }
}

```

## Firebase index

`ng g s firebase/services/firebase`

```
import { Injectable } from '@angular/core';

import { FirestoreService } from './firestore.service';
import { AuthService } from './auth.service';
import { StorageService } from './storage.service';

@Injectable({
    providedIn: 'root'
})
export class FirebaseService {
    public firestore: FirestoreService;
    public auth: AuthService;
    public storage: StorageService;
    constructor(
        firestoreService: FirestoreService,
        authService: AuthService,
        storageService: StorageService
    ) {
        this.firestore = firestoreService;
        this.auth = authService;
        this.storage = storageService;
    }
}


```