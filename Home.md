```
vagrant box add centos6.5_box_2 ./package.box
vagrant init centos6.5_box_2

vi Vagrantfile
 config.vm.network "private_network", ip: "192.168.33.17"
```

```
mysql -u root

mysql_config --socket

sudo touch /var/lib/mysql/mysql.sock
sudo chown mysql:mysql /var/lib/mysql/mysql.sock
sudo chmod 777 /var/lib/mysql/mysql.sock

sudo less /var/log/mysqld.log

[ERROR] InnoDB: auto-extending data file ./ibdata1 is of a different size

cd /var/lib/mysql
sudo rm ib*

sudo service mysqld start

mysql -u root -p

create database benzo_image_upload
use benzo_image_upload
```

```
CREATE TABLE `posts` (
  `img_id` int(11) NOT NULL AUTO_INCREMENT,
  `img_name` varchar(255) DEFAULT NULL,
  `created` datetime DEFAULT NULL,
  `modified` datetime DEFAULT NULL,
  PRIMARY KEY (`img_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8

insert into posts values (1,1,now(),nou());

mysql_upgrade -u root -p

mysql -u root -p benzo_image_upload

grant all on benzo_image_upload.* to benzo@localhost identified by 'benzobenzo123';

mysql -u benzo -p benzo_image_upload
SHOW GRANTS ;
```


ストレージエンジン:
データベースにデータを書き込んだり、読み込んだりするときに使われる基盤を「ストレージエンジン」

InnoDB
 レコードだけをロックする（行ロック）
 トランザクション機能がある

 更新に適している

MyISAM
 テーブル自体をロックする（テーブルロック）
 トランザクション機能がない

 参照、検索に適している

```
sudo curl -sS https://getcomposer.org/installer | php
The installation directory "/var/lib/mysql" is not writable


cd
sudo curl -sS https://getcomposer.org/installer | php
```

Composer:パッケージ管理システム

PHPプログラミング言語向けのソフトウェアおよび必要なライブラリの依存関係を管理する標準形式を提供する
アプリケーションレベルのパッケージ管理システムである。

Red Hat系Linux:Yum
Debian系Linux :APT
Node.js       :NPM

```
phpのバージョン確認
rpm -qa | grep php

php composer.phar create-project --prefer-dist cakephp/app benzoapp

cd benzoapp
bin/cake server -H 192.168.33.17 -p 8000
```

vi config/app.php
Datasources
を検索

'username' => 'benzo',  
'password' => 'benzobenzo123',  
'database' => 'benzo_image_upload',  
'timezone' => '+09:00',  

vi config/bootstrap.php
timezone
で検索

date_default_timezone_set('Asia/Tokyo');


bin/cake bake all posts

```
public function index()
    {
        /*
        $this->paginate = [
            'contain' => ['Imgs']
        ];
        */
        $posts = $this->paginate($this->Posts);

        $this->set(compact('posts'));
        $this->set('_serialize', ['posts']);
    }


public function view($id = null)
    {
        /*
        $post = $this->Posts->get($id, [
            'contain' => ['Imgs']
        ]);
        */

        $post = $this->Posts->get($id);

        $this->set('post', $post);
        $this->set('_serialize', ['post']);
    }

public function add()
      {
          $post = $this->Posts->newEntity();
          if ($this->request->is('post')) {
              $post = $this->Posts->patchEntity($post, $this->request->getData());
              if ($this->Posts->save($post)) {
                  $this->Flash->success(__('The post has been saved.'));

                  return $this->redirect(['action' => 'index']);
              }
              $this->Flash->error(__('The post could not be saved. Please, try again.'));
          }
          /*
          $imgs = $this->Posts->Imgs->find('list', ['limit' => 200]);
          $this->set(compact('post', 'imgs'));
          */
          $this->set('post', $post);
          $this->set('_serialize', ['post']);
      }

public function edit($id = null)
        {
            /*
            $post = $this->Posts->get($id, [
                'contain' => []
            ]);
            */
            $post = $this->Posts->get($id);

            if ($this->request->is(['patch', 'post', 'put'])) {
                $post = $this->Posts->patchEntity($post, $this->request->getData());
                if ($this->Posts->save($post)) {
                    $this->Flash->success(__('The post has been saved.'));

                    return $this->redirect(['action' => 'index']);
                }
                $this->Flash->error(__('The post could not be saved. Please, try again.'));
            }

            //$imgs = $this->Posts->Imgs->find('list', ['limit' => 200]);
            // $this->set(compact('post', 'imgs'));
            $this->set('post', $post);
            $this->set('_serialize', ['post']);
        }



vi src/Model/Table/PostsTable.php


public function initialize(array $config)
{
    parent::initialize($config);

    $this->setTable('posts');
    $this->setDisplayField('img_id');
    $this->setPrimaryKey('img_id');

    $this->addBehavior('Timestamp');
    /*
    $this->belongsTo('Imgs', [
        'foreignKey' => 'img_id',
        'joinType' => 'INNER'
    ]);
    */
}


public function buildRules(RulesChecker $rules)
{
   // $rules->add($rules->existsIn(['img_id'], 'Imgs'));

    return $rules;
}
```

```
Posts/view.ctp

<?= $this->Form->create($member, [
    'enctype' => 'multipart/form-data',
    'url' => ['controller' =>'TrnMemberImgs', 'action' => 'save'],
    'type' => 'file',
    'type' => 'post'                   //add
  ]); ?>
<fieldset>
<legend><?= __('画像登録') ?></legend>
<?php
        echo $this->Form->hidden('member_id',['value'=>$member->member_id]);
        echo $this->Form->file('img');     //add
        echo "<br>";
    ?>
</fieldset>
<?= $this->Form->button(__('アップロード')) ?>
<?= $this->Form->end() ?>
```

```
src/Controller/TrnMemberImgsController.php

<?php
namespace App\Controller;

use App\Controller\AppController;
use Cake\ORM\TableRegistry;
use App\Model\Entity\TrnMemberImg;

class TrnMemberImgsController extends AppController
{
  private $_img;
  private $_imgName;
  private $_fileName;

  public function save()
  {
    if ($this->request->is('post')) {

      $this->_img = $this->request->data['img'];

      $this->_fileName = $this->_img['name'];

      //DBにファイル名保存
      $this->_save();

    } else {
      $this->Flash->error('登録失敗');
      return $this->redirect('/posts/');
    }
      $this->Flash->success('登録完了');
      return $this->redirect('/posts/');
   }

   private function _save() {

     $this->_imgName = sprintf(
       '%s_%s_%s',
       time(),
       sha1(uniqid(mt_rand(),true)),
       $this->_fileName
     );

     //$savePath = '/uploads/'.$this->_imgName;
     $savePath = 'img/'.$this->_imgName;
     $res = move_uploaded_file($this->_img['tmp_name'], $savePath);

     if($res===false) {
       throw new \Exception('ファイルアップロードに失敗しました');
     }
     return $savePath;
   }

   private function _validateImageType() {
     $this->_imgType = exif_imagetype($this->_img['tmp_name']);
     switch($this->_imgType) {
       case IMAGETYPE_GIF:
        return 'gif';
       case IMAGETYPE_JPEG:
         return 'jpg';
       case IMAGETYPE_PNG:
         return 'png';
       default:
         throw new \Exception('拡張子がgif、jpg、pngでありません');
     }
   }
}

```